---
name: windows-github-actions
description: Run a Windows workload on a free GitHub Actions windows-latest runner, controlled entirely via CLI/API — dispatch a workflow, install portable or silent-install software, run GUI or headless jobs, take clean screenshots without popups/tooltips, and download artifacts. Use when a task needs Windows-only software, a Windows GUI, or heavy compute that should not run on the local machine.
category: Work and knowledge
---

# Windows on GitHub Actions

GitHub gives every repo a Windows machine: a `windows-latest` GitHub-hosted
runner (Windows Server 2025 Datacenter, x64, desktop session included).
This skill is the recipe for driving it from an agent: no RDP, no clicking
by hand — workflow file + PowerShell + API dispatch + artifact download.

## Runner facts (verified 2026-12-19)

- Standard runner, public repo: 4 vCPU, 16 GB RAM, 14 GB SSD, free and
  unlimited minutes for standard runners.
- Standard runner, private repo: 2 vCPU, 8 GB RAM, 14 GB SSD, and Windows
  minutes burn at a 2x multiplier against the included-minutes quota.
  Prefer a public repo when the workload contains nothing private; warn
  the user before making anything public that contains personal data.
- Image observed: Microsoft Windows Server 2025 Datacenter 10.0.26100,
  image `win25-vs2026`, desktop session 1024x768, admin user, UAC off.
- Network is fast: a 3.1 GiB official ZIP downloaded in 11.7 s in the
  reference run; 7z extraction took ~66 s. Big portable installs are fine.
- Job time limit is 6 hours; the machine is ephemeral — anything not
  uploaded as an artifact (or committed) is gone when the job ends.

## Shape of the solution

1. A repo (public for free minutes) with `.github/workflows/<name>.yml`,
   `on: workflow_dispatch`, `runs-on: windows-latest`, PowerShell steps.
2. Scripts in the repo (`scripts/*.ps1` or Python) so the workflow stays
   thin and every step is reviewable and idempotent.
3. Dispatch and monitor through the GitHub API (token with `repo` +
   `workflow` scopes, held in a credential store — never committed):
   `POST /repos/{owner}/{repo}/actions/workflows/{file}/dispatches`,
   then poll `/actions/runs` until the new run completes.
4. Download the run artifact via the API (follow the redirect to the
   signed URL without the auth header) and verify contents locally.

## Installing software

- Prefer portable ZIP builds from the vendor's official download host:
  download, verify size, extract with 7z (preinstalled), run the exe
  directly. No installer state, no reboot, easy to cache.
- If only an installer exists, most Windows installers are Inno Setup
  (`/VERYSILENT /NORESTART /SUPPRESSMSGBOXES`) or NSIS (`/S`); verify the
  switch against vendor docs, then check the installed exe exists and
  print its version as proof.
- Cache big downloads with `actions/cache` keyed on the version when the
  same tool is installed repeatedly.
- Databases and services: check what the image already ships, otherwise
  install via Chocolatey or the vendor installer; for a quick web DB UI,
  a single-file tool such as Adminer under `php -S` works well.
- Ephemeral runner passwords (local DB root etc.) may live in the
  workflow; real user credentials, tokens, and personal data never do.
  Strip saved passwords out of any config/workflow files before pushing
  to a public repo.

## Headless vs GUI

- Headless first: most tools have a CLI/batch mode. Watch for flags that
  keep the process alive after finishing (for example KNIME's `-noexit`
  hangs the job) — always bound steps with timeouts and kill leftovers.
- Extensions/plugins can usually be installed headlessly too (for
  Eclipse-based tools: `-application org.eclipse.equinox.p2.director`).
- GUI works: the runner has a real desktop session. Launch the app,
  wait for the window, drive it with PowerShell + Win32 calls or
  UI automation, and screenshot with
  `System.Windows.Forms`/`System.Drawing` `CopyFromScreen`.

## Clean screenshots

A screenshot with a first-run dialog or tooltip over the content is not
evidence. Before capturing:

- Pre-seed app preferences/workspace so first-run dialogs (telemetry
  consent, welcome tours, update prompts) never appear; if one does,
  dismiss it and wait for the UI to settle.
- Park the mouse in a corner so no hover tooltip is showing.
- Maximize the app window, wait a fixed settle time, capture, then
  visually verify every screenshot: no popup, no tooltip, content
  readable. Re-capture instead of shipping a blocked shot.
- Redact personal identifiers (names, IDs, account names) by pixelating
  those regions before sharing screenshots publicly, and re-verify.

## Verification habits

- Print OS caption/version, tool versions, file sizes, and timings into
  the log; the log plus artifacts are the proof the run did the work.
- Assert expected outputs in the job (row counts, exit codes, file
  existence) and fail the job when they do not match.
- Report minutes honestly: private-repo Windows time counts double.

## Example

`examples/windows-workload.yml` in this skill is a minimal dispatchable
workflow: prints runner specs, downloads and extracts a portable tool,
runs a headless smoke test, takes a desktop screenshot, and uploads
logs + screenshot as an artifact. Adapt the download URL and commands.

## Limits

- No persistent machine, no inbound connections, no GPU on standard
  runners, 14 GB SSD shared with the preinstalled toolchain.
- Public-repo minutes are free for standard runners; larger runners and
  private-repo overage are billed. Check current GitHub pricing before
  promising "free" for anything beyond the standard shape above.
- Respect the software's license and the service's terms; this is a CI
  runner, not a general-purpose free VPS for unrelated hosting.
