# Non-Modal and Grok Bot Prose Flows

Detail for [setup-wizard.md](setup-wizard.md). Shared rules there — first-run detection, Research Continuation Override, cookie/setup mechanics, ScrapeCreators outcomes, source opt-in, and the treg offer — govern both flows; this file holds the conversational sequence for hosts without modals.

## Non-Modal Prose Flow

For hosts without interactive modal prompts (OpenClaw, Codex, Cursor, Gemini CLI, raw CLI). Same work as the Modal Flow, done conversationally. Run in order; wait where it says to wait.

**1. Welcome.** Run `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --welcome` and show its stdout to the user verbatim (do not summarize or reformat). The welcome is engine-owned so it renders the same everywhere.

**2. Cookie consent (ask before reading anything).** Resolve recorded consent per **Cookie consent and setup mechanics** in [setup-wizard.md](setup-wizard.md); if it grants, run the recorded-consent setup there, skip the cookie question, and take the root Reddit session offer route. Otherwise ask that section's consent question without its first sentence ("Auto setup installs…") and closing "Include X?", starting `May I read your browser cookies for X/Twitter and other logged-in sources now and on later research runs?` and ending `(yes / no)`. **Wait for the answer.**
- On **yes** → run the Yes branch in [setup-wizard.md](setup-wizard.md), then, as its own step, take the root Reddit session offer route and ask its separate yes/no. The saved-browser, refusal, install, and extras-host rules there apply.
- On **no** → run the Skip/no X branch in [setup-wizard.md](setup-wizard.md); it still writes `SETUP_COMPLETE`. Then take the root Reddit session offer route. If the invocation already includes a topic, research it now (`--no-browser-cookies` if Reddit got a no), then resume the deferred onboarding in the same run after the findings: the ScrapeCreators offer (step 4), source tier (step 4b) if a key is saved, then the treg offer (step 4c). Do not re-ask cookie consent as part of the resume.

**3. Browser-data permission remediation (macOS only).** Apply the macOS remediation in [setup-wizard.md](setup-wizard.md).

**4. ScrapeCreators offer (every first run; consent before browser launch).** Explain the ScrapeCreators terms in [setup-wizard.md](setup-wizard.md). Ask, e.g.: `Want to add TikTok and Instagram? Your key also spends credits on Reddit search below 5, YouTube search below 3, and transcripts. LAST30DAYS_YT_SC_MIN_ITEMS=0 makes YouTube search empty-only. GitHub signup grants 10,000 free calls and opens a browser for a code. (yes / no)` **Wait for the answer.**
- On **yes** → run the two-command GitHub signup in [setup-wizard.md](setup-wizard.md) and handle its outcomes there.
- On **no** → note they can run it later by asking to set up ScrapeCreators, then continue.

**4b. Source tier (after saving a key).** Ask the source opt-in question in [setup-wizard.md](setup-wizard.md) as: `Recommended adds TikTok + Instagram posts and top comments, plus YouTube comments. Everything also adds Threads + Pinterest (more credits). (recommended / everything)` **Wait for the answer**, then append the chosen `INCLUDE_SOURCES` line and confirm as stated there.

**4c. treg offer (after step 4 or 4b, whatever the ScrapeCreators answer).** Show the **treg offer** text in [setup-wizard.md](setup-wizard.md) and ask `Sign in to treg with GitHub? (yes / no)` **Wait for the answer**, then follow its yes or skip rule.

**5. Complete.** Once `SETUP_COMPLETE=true` is written, proceed to research. Setup stdout is what this run installed, not the runtime source list; the engine diagnostic is authoritative. On Codex desktop, Cursor, Gemini CLI, and raw folder-mode hosts, `.claude/last30days.env` is ignored unless `LAST30DAYS_TRUST_PROJECT_CONFIG=1` is set from the process environment or global config; report a project file as active only when the engine names it as the config source.

## Grok Bot Prose Flow

For a Grok Bot host. The GROK BOT HOST RULE in the root SKILL.md applies throughout: `LAST30DAYS_HOST=grok-bot` is exported in every shell that runs the engine, including every command below. Same conversational shape as the Non-Modal Prose Flow, no modals, and the bot's own X tools come first: on this host the engine never reads a browser session and X runs only through official access. Run in order; wait where it says to wait.

**1. Host key + welcome.** Persist the host signal so later runs and `doctor` see it: if `~/.config/last30days/.env` is missing, `mkdir -p ~/.config/last30days && touch ~/.config/last30days/.env`; then append one line `LAST30DAYS_HOST=grok-bot` (append-only with `>>`; never `>`). Then run `"${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" --welcome` and show its stdout verbatim.

**2. X tools (primary — check this before offering any key).** Look for an X post-search tool in this session, for example `search_posts_all`: first Grok Bot's built-in X tools (namespace `x`), then the "X for Grok Bot" plugin's tools. Any tool that searches posts by query counts; tell the two apart by where the tool comes from, never by its name.
- **Present** → tell the user: `X is ready - it runs through Grok Bot's own X access with full 30-day coverage, nothing to configure.` On every research run follow [grok-bot-x.md](grok-bot-x.md) in full, and export `LAST30DAYS_X_HOST_LANE=1` next to `LAST30DAYS_HOST=grok-bot` only in an engine shell whose fetch returned posts: per planned X query (at most 2) a `topic` call sized 10 / 30 / 60 by depth (`--quick` / default / `--deep`) with `-is:retweet` and the window; per `--x-handle`, a `from` call of 8 and a `mention` call of 5; per user-passed `--x-related` handle, a `related` call of 3; written to a `last30days-x-posts/1` envelope (`schema`, `provider`, `generated_at`, `topic`, `window`, `status`, `calls` tagged `topic` / `from` / `mention` / `related`, each post exactly `id`, `author_handle`, `created_at`, `text`, `likes`, `reposts`, `replies`, `quotes`); if the tool rejects the window or count parameters, omit them and write `status: partial` with `error: window-unsupported`; pass the file as `--x-posts <file>`. Skip step 3.
- **Absent** → continue to step 3.

**3. Backup key (only when neither is present).** Say, then wait: `This session has no X search tools, so X needs a key. Best fix: add the "X for Grok Bot" plugin and connect X inside Grok Bot (it provisions an X developer account for you, with credits included). Otherwise paste an X_BEARER_TOKEN from the X developer console - recent posts, about the last week, unless your X developer project has full-archive access - or an XAI_API_KEY from console.x.ai. Or skip X for now. (bearer / xai / skip)`
- On a pasted key → persist it only through the engine's key-write path, feeding stdin from a single-quoted heredoc. Never an ad-hoc shell write of the value, never interpolate it into a command line:

  ```bash
  "${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" setup --store-key X_BEARER_TOKEN <<'KEY_EOF'
  {PASTED_VALUE}
  KEY_EOF
  ```

  Use `setup --store-key XAI_API_KEY` for an xAI key. The engine prints `X_BEARER_TOKEN=****` (or `XAI_API_KEY=****`) plus a JSON `persisted` line; never echo the value back, and confirm only in the masked `NAME=****` form. Running it again with a new value replaces the stored one (that is how a rejected key is rotated). A `"persisted": false` means the write failed: say so and do not claim X is active.
- On **skip** → append `X_DECLINED=grok-bot` to `~/.config/last30days/.env` (append-only) so later runs stay quiet about X: no unlock pitch, no second key question. If the invocation already includes a topic, research it right after step 4 and resume steps 5-6 after the findings.

**4. Setup (free CLIs, no browser reads).** Run `"${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" setup` (the plain form; on this host it reads nothing from a browser). It best-effort installs yt-dlp (YouTube), the Digg CLI, arXiv, Techmeme, News RSS, and Yahoo Finance and writes `SETUP_COMPLETE=true`. Show what was installed, including whether Digg landed on PATH or was upgraded.

**5. ScrapeCreators offer, source tier, and treg offer.** Run steps 4, 4b, and 4c of the Non-Modal Prose Flow above exactly as written there (GitHub device-code signup with `setup --github-start` then `setup --github-poll`; the engine persists the key and masks it).

**6. Complete.** Confirm `SETUP_COMPLETE=true` is in `~/.config/last30days/.env` (append it if `setup` did not run) and proceed to research (with the host signal, and `LAST30DAYS_X_HOST_LANE=1` exported when the X fetch returned posts). Setup stdout is what this run installed, not the runtime source list; the engine diagnostic at research confirmation is authoritative.
