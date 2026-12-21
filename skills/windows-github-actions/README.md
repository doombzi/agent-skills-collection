# Muse skill: Windows on GitHub Actions

A skill for Muse (and any agent that reads `SKILL.md` files) to run a
Windows workload on a free GitHub Actions `windows-latest` runner,
controlled entirely via CLI/API: dispatch a workflow, install portable
or silent-install software, run GUI or headless jobs, take clean
screenshots without popups/tooltips, and download artifacts.

- `SKILL.md` — the skill itself: runner facts, install patterns,
  headless vs GUI, clean-screenshot rules, verification habits, limits.
- `examples/windows-workload.yml` — a minimal dispatchable workflow:
  runner specs, portable-tool download/extract, headless smoke test,
  desktop screenshot, artifact upload.

Standard `windows-latest` runners are free and unlimited on public
repositories (4 vCPU, 16 GB RAM, 14 GB SSD, Windows Server 2025).
Private repositories get a smaller machine and Windows minutes burn at
a 2x multiplier. See `SKILL.md` for details and limits.

MIT licensed.
