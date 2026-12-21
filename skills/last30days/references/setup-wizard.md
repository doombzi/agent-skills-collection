# First-run setup and source repair

Read when either root setup or repair gate applies. For first-run setup, follow Step 0 below, then open the one host flow it routes to. After onboarding, resume the original requested route, including discovery; do not replace it with ordinary topic research.

**Repair entry (including when `SETUP_COMPLETE=true`):** for a requested repair or a doctor's host-specific prescription, open [setup-manual-repair.md](setup-manual-repair.md) with `muse.read` and go directly to the applicable Manual Setup Guide subsection. Skip Step 0, its welcome, offers, source-tier prompts, and topic picker. That guide's completion tail applies only to onboarding: during repair, do not write `SETUP_COMPLETE=true`, and do not start research unless it was requested. Return to the original request after the authorized repair or repair guidance.

Carry out only the authorized repair. Reading this guide or a doctor prescription does not authorize installs, browser launches, cookie reads, or configuration writes. Browser access requires explicit browser-cookie consent. Existing authorization still applies; a refusal, skip, or no answer is not consent. On a `LAST30DAYS_HOST=grok-bot` host, use only **X on a Grok Bot (repair)** in [setup-manual-repair.md](setup-manual-repair.md) for X; never read a browser session or use the Linux / Mac mini repair. Preserve the MacBook exception, human login handoff, and block/challenge/rate-limit stop rules in the applicable subsection.

## Step 0: First-Run Setup Wizard

**Always execute Step 0 before Step 1 (topic research in the research runbook), even when the user provided a topic.** If the user typed `/last30days Mercer Island`, preserve that topic while handling the first-run choice. The wizard may ask for browser-cookie consent, but declining or skipping X must never stop the requested research.

**Research Continuation Override (dominates every optional onboarding step):** when the invocation already includes a topic and the user declines X/browser-cookie access inside Auto setup, run the cookie-free setup path, then immediately research that topic with the sources that are available. When the user chooses Skip for now, mark setup complete and immediately research without running setup. In either case, skip the ScrapeCreators offer, source-tier prompt, treg offer, retry prompt, and first-topic picker until after the useful research response. Do not ask another X question in the same run. After the findings, report X once as an optional omitted source without an unlock pitch, **then resume the deferred onboarding in the same run: present the Step 4 ScrapeCreators offer, Step 5 source opt-in if a key gets saved, then the Step 5b treg offer.** Deferred is not dropped — `SETUP_COMPLETE=true` is already written, so a later invocation skips Step 0 entirely and this run is the only chance to make the offer. The first-topic picker stays skipped (a topic was already supplied), and the resume never re-asks X/browser-cookie consent. Browser-cookie reads still require explicit consent; a skip or no answer is never consent.

**You are the conversational driver.** The Python setup script does only mechanical work (cookie reads, tool installs, the GitHub device-auth flow) — it cannot prompt the user, because it runs as a non-interactive subprocess. Consent happens here, in chat: you ask, the user answers, and you gate each subprocess call on the answer. Do not just run `setup` and report the result.

**First-run detection (silent, no commands, no output to user):**
- If `SETUP_COMPLETE=true` is available from process env, project config (`.claude/last30days.env`), global config (`~/.config/last30days/.env`), or the setup check reports configured credentials, skip Step 0 entirely and return to the root dispatch for the original request (for topic research, the research runbook's Parse User Intent). Do not announce that setup is complete; the user does not need a status message on every run.
- Do not treat the absence of `~/.config/last30days/.env` alone as a first run. Credentials may live in process env, project config, macOS Keychain (`last30days-<KEY>`), pass(1), or host-provided auth.
- Detect first-run from key presence and setup status, not by dumping files. Do not print `.env` contents or credential values.
- `--preflight` is an opt-in inspector (what this run would read or write, ignored project config). Do not run it as a required first-run step.
- If no setup marker or credential source is present, this is a first run.

**Modal requirement:** preserve the guided welcome → Auto/Manual/Skip → cookie consent → Reddit session (X yes or skip) → ScrapeCreators offer → source opt-in → treg offer → first-topic picker flow. Do not replace the modal flow with silent setup or prose-only onboarding.

**Platform split — run exactly one branch**, opening its detail file with `muse.read`:
- **WebSearch and AskUserQuestion available (Claude Code):** [setup-modal-flow.md](setup-modal-flow.md).
- **Neither (OpenClaw, Codex, Cursor, Gemini CLI, raw CLI):** the Non-Modal Prose Flow in [setup-prose-flows.md](setup-prose-flows.md) — same work conversationally, without modals. Cursor stays here.
- **Grok Bot** (the GROK BOT HOST RULE in the root SKILL.md): the Grok Bot Prose Flow in [setup-prose-flows.md](setup-prose-flows.md). The bot's own X tools come first, any backup key is written only through the engine, and no browser session is read.

The shared sections below — cookie consent and setup mechanics, ScrapeCreators, source opt-in, treg offer — are the single copy every host flow points back to. Step numbers in them are the Modal Flow's; the prose flows name their equivalents (4 / 4b / 4c).

## Cookie consent and setup mechanics

First resolve recorded consent: run `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --resolve-browser-consent` with the same environment and working directory you will use for setup. If it succeeds and stdout is exactly `granted`, run `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --use-recorded-browser-consent` in the same environment and working directory. If setup succeeds and does not print `not-granted`, skip the cookie question and take the root Reddit session offer route. Otherwise ask, in the host flow's form, this question:

"Auto setup installs the free CLIs either way - yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance. May I read your browser's x.com cookies for X/Twitter and other logged-in sources now and on later research runs? On macOS I check Chrome and other Chromium browsers first, then Firefox and Safari. On Windows and Linux I use Firefox, with Windows Firefox as a fallback under WSL. Your existing browser selection takes precedence. Setup remembers successful browser names, never cookie values. macOS Keychain may prompt again on later runs; choose Always Allow if you want continuing OS access. You can stop native, CDP, and sidecar reads by setting BROWSER_CONSENT=false or FROM_BROWSER=off in your active configuration. Include X?"

- **Yes:** run `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --allow-browser-cookies`. The engine saves `BROWSER_CONSENT=true`; do not append a duplicate marker. Then take the root Reddit session offer route and ask its one question.
- **Skip/no X:** run `FROM_BROWSER=off "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup`. No cookie reads; the free CLIs still install; the engine saves `BROWSER_CONSENT=false`, so the refusal also applies on future runs. Then take the root Reddit session offer route. A waiting topic follows the Research Continuation Override (`--no-browser-cookies` if Reddit got a no).
- **xAI key instead (Modal Flow option):** ask them to paste an api.x.ai key, write `XAI_API_KEY` to `.env`, then run the `FROM_BROWSER=off` setup above. No cookie read.

**Grok CLI is an opt-in backup.** Do not check for or offer it during setup. If the user mentions a Grok account, tell them they can pin `LAST30DAYS_X_BACKEND=grok` in `.env` after `grok login`. Do not call it free; it needs a Grok plan.

The consented `setup --allow-browser-cookies` run extracts cookies using the platform order explained in the prompt. Unless `FROM_BROWSER` is already configured, setup saves the browsers that supplied complete cookies as a comma-separated `FROM_BROWSER` list, including Chromium browsers. It normalizes Windows Firefox's `firefox-wsl` source label to `firefox`. It never saves cookie values. Later research reads those browser sessions again; macOS Keychain may prompt again. `BROWSER_CONSENT=false` or `FROM_BROWSER=off` disables native, CDP, and sidecar reads. A later consented setup replaces a saved refusal, but an explicit `FROM_BROWSER=off` still blocks reads until changed. `AGENTCOOKIE=off` disables only the sidecar; `on` cannot override refusal.

Setup also best-effort installs yt-dlp (YouTube), the free keyless Digg CLI (`digg-pp-cli` via `@mvanhorn/printing-press-library install digg --cli-only`; activates only when on the **agent subprocess PATH**, typically `$HOME/.local/bin`; reports honestly if off-PATH; recommend-only if `npx` is unavailable), plus the free keyless arXiv, Techmeme, News RSS, and Yahoo Finance CLIs. A Digg CLI too old for the engine is upgraded, or setup prints the upgrade command. Show what was found and installed, including whether each CLI landed on PATH (active) or off-PATH (not yet active).

**Extras-host X login (Linux / Mac mini / Darwin agentcookie sink; MacBook skips, and `LAST30DAYS_HOST=grok-bot` skips).** After consented setup, use `box_chrome_login.py` and follow the live CDP steps in **X on Linux / Mac mini (repair)** in [setup-manual-repair.md](setup-manual-repair.md). Hand sign-in to the user. Set `BROWSER_CDP_URL=http://127.0.0.1:18800` when Chrome uses port 18800. Retry setup with the same consent flag. Stop the retry if recorded setup prints `not-granted`. A waiting topic does not defer this step.

**macOS browser-data permission remediation.** After consented `setup`, if stderr says `X cookie access was permission denied`, name the browser; if it says `Permission denied reading Cookies.binarycookies`, name Safari. Advise: `Check System Settings > Privacy & Security permissions for your terminal or agent app. Full Disk Access may help, but may not unlock another app's data. You can supply AUTH_TOKEN and CT0 manually or use XAI_API_KEY.` Offer one retry only when no research topic is waiting; otherwise continue with available sources.

## ScrapeCreators offer (Step 4 / prose 4)

Every first run, unless the Research Continuation Override already started a waiting topic — then this is the deferred resume after the findings. Terms, shown before asking in the host flow's form:

ScrapeCreators adds TikTok/Instagram posts and top comments, plus YouTube comments. The key grants 10,000 free calls (then PAYG, no card or cut) and spends credits on Reddit search when free results are fewer than 5 items, YouTube search below 3 yt-dlp videos, and YouTube transcript rescue. Set `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` or `LAST30DAYS_YT_SC_MIN_ITEMS=0` for empty-only search fallback. Each YouTube backfill can fetch transcripts; a retry can spend again. Reddit comments remain free via shreddit. `LAST30DAYS_REDDIT_BACKEND=scrapecreators` pins Reddit to ScrapeCreators.

**GitHub signup (recommended — most free calls)** is two commands:
1. **Run `--github-start` in the foreground** (~1-2s): `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-start`. It copies the code to the clipboard, opens the browser, and prints JSON plus a `Your GitHub code: XXXX-XXXX` line.
   - `status == "already_registered"` (a key was already saved): tell the user "You're already set up - your existing ScrapeCreators key is active" and stop; do not run poll.
   - `status == "error"`: show the message and offer the web option below.
2. **Show the code.** Read the `user_code` from the output and output one chat message: "Enter this code on the GitHub page: **XXXX-XXXX** - it's already on your clipboard, so just paste (Cmd+V) and click Continue." If the clipboard copy failed, tell them to type it.
3. **Run `--github-poll`** (background with a 5-minute timeout, or foreground): `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-poll`. Parse the **last** JSON line of its stdout for the final status:
   - `status == "success"` with `"persisted": true`: the engine persisted the key (masked `api_key` — never echo it); confirm "You're in! 10,000 free calls. TikTok/Instagram, Reddit search below 5, YouTube search below 3, and transcript rescue are active. LAST30DAYS_YT_SC_MIN_ITEMS=0 makes YouTube search empty-only."
   - `status == "success"` but `"persisted": false` (key write failed): do not claim sources are active — tell the user signup worked but saving the key failed, and have them add `SCRAPECREATORS_API_KEY=<key>` to `~/.config/last30days/.env` manually (get the value from scrapecreators.com).
   - `status == "error"` with `message == "Authorized but failed to fetch API key"` (exact match; often also `"reason": "no_api_key"`): GitHub authorized fine — do not say auth failed. This usually means your GitHub is **already linked** to a ScrapeCreators account. Tell the user: "GitHub authorized, but I couldn't auto-grab your ScrapeCreators key - your GitHub is probably already linked to an account. Get your key at scrapecreators.com and paste it here, or Skip." Then accept a pasted key (write `SCRAPECREATORS_API_KEY` to `.env`) or offer the web/skip options.
   - `status == "error"` with `message` containing `ScrapeCreators profile failed` (or `"reason": "upstream_error"`): GitHub authorized fine — do not say auth failed, and do **not** say the GitHub is already linked. ScrapeCreators returned a server error after auth. Tell the user: "GitHub authorized, but ScrapeCreators had a server error minting your key - this is on their side, not yours. Sign up or log in at scrapecreators.com, grab a key there, and paste it, or Skip / retry later." Accept a pasted key or offer web/skip. Do not imply they already have a working linked account.
   - `status == "timeout"`, or any other `status == "error"` message: show "GitHub auth didn't complete - no worries, sign up at scrapecreators.com or try again later," then offer the web option below.
- **One-shot fallback:** hosts that prefer a single call can still run `setup --github` (foreground), which chains start+poll; tell the user first that a code will appear on their clipboard to paste.

**Web / have-a-key / skip:** open scrapecreators.com (Google sign-in) or accept a pasted key, and write `SCRAPECREATORS_API_KEY={key}` to `~/.config/last30days/.env`. On skip, TikTok/Instagram, paid Reddit/YouTube backfill, and transcript rescue stay off; free sources and Reddit comments still work.

## Source opt-in (Step 5 / prose 4b)

Only if a ScrapeCreators key was saved, not if skipped. Comments are the default, never an opt-in — there is no posts-only tier. Text shown before asking:

Your key is set. On by default: TikTok + Instagram (posts AND top comments), and YouTube comments. Reddit search stays on the free keyless path (ScrapeCreators backfills search when it returns fewer than 5 items); Reddit comments stay free via shreddit. Want the widest net?

Backfills run regardless of tier: Reddit with fewer than 5 free items, YouTube below 3 yt-dlp videos.
- **Recommended** — TikTok + Instagram posts and top comments (ranked by votes), plus YouTube comments. Append `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments` to `~/.config/last30days/.env` (the list must include `tiktok,instagram` so they are not treated as excluded). Confirm: "TikTok, Instagram, and top YouTube/TikTok/Instagram comments are on."
- **Everything** — the above plus Threads and Pinterest searches. Most coverage, most credits. Append `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments,threads,pinterest`. Confirm: "Everything's on: posts + comments for TikTok/Instagram/YouTube, plus Threads and Pinterest."

## treg offer (Step 5b / prose 4c, and the existing-key question)

It follows the ScrapeCreators step whether that key was saved, declined, or failed. If `.env` already has `TREG_API_KEY`, skip the sign-in and ask the existing-key question instead. Offer text, shown before asking: `treg adds LinkedIn posts and people, and Amazon reviews for shopping questions. Sign-in uses your GitHub account. treg then receives your search queries and, on person runs, person names, employers and LinkedIn handles. Calls are billed to your treg team's balance. LinkedIn runs by default, and Amazon runs for shopping questions. LinkedIn search uses ScrapeCreators when you have that key.`
- On yes: if `command -v treg` finds nothing, name treg's published installer script, `https://treg.to/install.sh` (CONFIGURATION.md has the command), and run it only after the user agrees. Run `treg login --github --source last30days` in the foreground (GitHub sign-in in the browser), then store the key and record the answer (the offer is the disclosure):

  ```bash
  "${LAST30DAYS_PYTHON}" -c "import json,pathlib;print(json.loads((pathlib.Path.home()/'.treg/config.json').read_text())['token'])" | "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --store-key TREG_API_KEY
  "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --treg-disclosure accepted
  ```

  Run the second command only after the first prints `"persisted": true`. If the login or the store fails, say so and write nothing. Never ask for, paste, or echo the key.
- On skip, no, or no answer: write nothing. A skip is never consent; LinkedIn and Amazon stay opt-in.
- **Existing key.** When `--diagnose` stderr prints `treg-disclosure-pending`, a key from an earlier version has no answer yet. Before research, show the offer text without its sign-in sentence and ask once (a modal question where the host has one, else `(yes / no)`). Yes: `setup --treg-disclosure accepted`. An explicit no: `setup --treg-disclosure declined`, which keeps v4.10 behavior and is never asked again. No answer writes nothing. Research continues either way. Rerun the flag to change the answer.

## Detail Files

- `~/workspace/custom-skills/last30days/references/setup-modal-flow.md` — Claude Code modal sequence with its exact welcome, setup, cookie, ScrapeCreators, source, treg, and first-topic wording; open with `muse.read` when the host has WebSearch and AskUserQuestion.
- `~/workspace/custom-skills/last30days/references/setup-prose-flows.md` — Non-Modal Prose Flow (OpenClaw, Codex, Cursor, Gemini CLI, raw CLI) and Grok Bot Prose Flow, including Grok Bot X-tool check, backup-key storage, and host-lane envelope; open with `muse.read` for either host.
- `~/workspace/custom-skills/last30days/references/setup-manual-repair.md` — Manual Setup Guide and source repair: per-source credentials, X on a Grok Bot (repair), X on Linux / Mac mini (repair) with agentcookie and live-Chrome CDP steps, optional sources, and `.env` append-only rules; open with `muse.read` on Manual setup or any repair.
