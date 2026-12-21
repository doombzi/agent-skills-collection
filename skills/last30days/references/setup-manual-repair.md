# Manual Setup Guide and Source Repair

Detail for [setup-wizard.md](setup-wizard.md). Shown when a Claude Code user picks "Manual setup", or for anyone who wants to configure by hand; also the repair entry's target — for a requested repair or a doctor's host-specific prescription, go directly to the applicable subsection below. Present as plain text (not blockquoted).

Repair limits from [setup-wizard.md](setup-wizard.md) govern here: carry out only the authorized repair, browser access requires explicit browser-cookie consent, and the completion tail at the end of this guide applies only to onboarding — during repair, do not write `SETUP_COMPLETE=true` and do not start research unless it was requested.

The magic of /last30days is Reddit comments + X posts together — and both are free. Add these to `~/.config/last30days/.env`:

**X/Twitter (pick one — the most important source):**
- `X_BEARER_TOKEN=xxx` — the official X API v2 (`api.x.com`) with an app-only bearer from the X developer console. Recent posts, about a week back on the Basic tier, unless your X developer project has full-archive access. Persist it with `setup --store-key X_BEARER_TOKEN` (value on stdin, masked in output). Outside a Grok Bot host also add `LAST30DAYS_X_BACKEND=xapi` so the engine selects it (`doctor` says so when the bearer is set without it).
- **Grok CLI (no X credential):** install with `npm install -g @xai-official/grok` (see https://docs.grok.com/ for other install options), then `grok login`. No X account, no cookies, no API key. Needs a Grok plan; calls draw on it.
- `FROM_BROWSER=auto` — free. Reads your x.com login cookies live at search time: Firefox and Safari first, then Chromium browsers on macOS; Firefox only on Windows and Linux, with a Windows Firefox fallback under WSL. Cookie values are never saved to disk. Chromium reads may prompt for macOS Keychain access again; choose Always Allow for continuing OS access. A saved `BROWSER_CONSENT=false` blocks these reads until you consent again. Set `BROWSER_CONSENT=false` or `FROM_BROWSER=off` to disable native, CDP, and sidecar reads.
- `XAI_API_KEY=xxx` — no browser access needed. Get a key at api.x.ai. Best for servers.
- `XQUIK_API_KEY=xxx` — keyless-style X via Xquik.
- `AUTH_TOKEN=xxx` + `CT0=xxx` — paste your X cookies manually (x.com → F12 → Application → Cookies).

**X on a Grok Bot (repair).** On a `LAST30DAYS_HOST=grok-bot` host X runs only through official access, so if X returns nothing there: confirm Grok Bot's built-in X tools (namespace `x`) are in the session and the fetch ran before the engine command; otherwise add the "X for Grok Bot" plugin and connect X inside Grok Bot (the X connector lane), or add `X_BEARER_TOKEN` (recent posts, about the last week, unless your X developer project has full-archive access) or `XAI_API_KEY` from console.x.ai through `setup --store-key <NAME>`, or, when the footer reports X API credits exhausted (`payment-required`), top up credits in the X developer console. Nothing in the Linux / Mac mini repair section below applies on a Grok Bot.

**X on Linux / Mac mini (repair).** These hosts (never a `LAST30DAYS_HOST=grok-bot` host) can't decrypt a local Chrome cookie store, so if X returns nothing there, feed bird a cookie pair one of these ways (a MacBook does not do any of this — it uses its Keychain / Firefox / Safari extract; do not launch box-chrome on a MacBook):
- **agentcookie sidecar:** get permission before reading cookies. Install the CLI and set `AGENTCOOKIE=on` or `BROWSER_CONSENT=true`. Cookie refusal and `AGENTCOOKIE=off` disable it.
  - For sidecar-only access, get explicit permission to read `agentcookie` cookies and withdraw refusal. Set `AGENTCOOKIE=on`; remove `BROWSER_CONSENT` and `FROM_BROWSER` from the process environment, global `.env` (honor `LAST30DAYS_CONFIG_DIR`), and trusted `.claude/last30days.env`. Both must stay absent to keep native/CDP reads off; `BROWSER_CONSENT=true` permits CDP.
- **Live Chrome login over CDP (the proven extras-host path).** The engine reads a live signed-in Chrome over the DevTools Protocol, but you must launch that Chrome on the extras port and log in first — `setup --allow-browser-cookies` alone opens no window. Steps (a MacBook skips all of this):
  1. Set `AGENTCOOKIE=off` for this harvest so a sidecar can't mix in a different pair (leave it unset again after success).
  2. Launch a throwaway login Chrome on extras port **18800** (`SAND_CHROME_REMOTE_DEBUG_PORT=18800`, not box-chrome's `9222`+display default) via `box-chrome` (`--class=box-chrome`) — never raw `google-chrome-stable` or a custom `--class`, and do not require a `GrokAgent` UA token (`/tmp/sand-ua-token-disabled`). Run with `--exec` so the helper verifies a private `0700` per-user profile dir before launch (omit `--exec` to print the recipe; MacBook skips):
     ```
     "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/box_chrome_login.py" --exec
     ```
     On an unsafe/unusable profile directory error (e.g., symlinked `~/.cache`), stop and retry with `--profile-dir <dir>` pointing to a private `0700` dir under a trusted non-symlink path. If `box-chrome` is missing, sign into x.com in an existing remote-debugging Chrome and pin `BROWSER_CDP_URL` to it instead.
  3. Do not fill the login form and do not drive the page (no Playwright/Puppeteer/computerUse/xdotool, no typing credentials). Wait until the x.com login page is actually visible, then hand the desktop / computer-preview to the human: "Log into X in this Chrome window." (A HUD over the login is OK only as a handoff, never to click the page.)
  4. After the user hands back the window, confirm they are signed in at x.com/home. Set `BROWSER_CDP_URL=http://127.0.0.1:<port>` using Chrome's actual debug port (`18800` in the command above). If `LAST30DAYS_CONFIG_DIR` is empty, set the endpoint in the research environment and skip the setup retry that writes configuration. For a fresh yes, set `BROWSER_CONSENT=true` in that research process too. For a recorded grant, keep the active consent settings. Honor `FROM_BROWSER=off` in either case. Otherwise, set the endpoint in the setup retry's environment. To persist a new endpoint, append it to the `.env` under `LAST30DAYS_CONFIG_DIR` when nonempty or to `~/.config/last30days/.env` when unset. Do not write `AUTH_TOKEN` or `CT0`. The engine reads the pair live. For onboarding, retry with the same consent flag. For a standalone repair, run `setup --allow-browser-cookies` only after a fresh yes. Stop the retry if recorded setup prints `not-granted`.
  5. If X shows a block / challenge / rate-limit, stop — tell them to wait and retry later. Do not keep launching Chromes.
- **`XAI_API_KEY=xxx`** — key-based X, no browser at all.
- **Grok CLI** — run `grok login`, then pin `LAST30DAYS_X_BACKEND=grok` (pin-only; a leftover grok login never auto-steals the X lane). Needs a Grok plan.

**Reddit (free, works out of the box):**
- Free keyless discovery (Reddit search + shreddit) gives threads + top comments with upvote counts. No setup required.
- `SCRAPECREATORS_API_KEY=xxx` — optional Reddit search backfill when the free path returns **fewer than 5 items** (default floor). A run makes at most one ScrapeCreators Reddit backfill per distinct query, date window, and subreddit set, and a backfill is several API calls (searches plus comment fetches, roughly 10 at default depth). Set `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` to backfill only when the free path returns nothing, or `LAST30DAYS_REDDIT_BACKEND=scrapecreators` to make ScrapeCreators primary.
- Logged-in session (optional, its own consent; may breach Reddit's terms): `setup --reddit-session` finds the browser holding your `reddit_session` cookie and saves its name as `REDDIT_FROM_BROWSER`, never the value. `REDDIT_BROWSER_CONSENT=false` turns it off.

**YouTube (free, open source):**
- Run `brew install yt-dlp` (or `pip install yt-dlp`) — enables YouTube search + transcripts.
- `SCRAPECREATORS_API_KEY=xxx` — paid search backfill below 3 yt-dlp videos and transcript rescue. `LAST30DAYS_YT_SC_MIN_ITEMS=0` makes search empty-only; a retry may spend again.

**Digg (free, keyless):**
- Run `npx @mvanhorn/printing-press-library install digg --cli-only` — installs the Digg CLI for trending news, GitHub stars, and pipeline feeds. Activates when `digg-pp-cli` is on your PATH (typically `$HOME/.local/bin`).

**GitHub Issues/PRs (free, no key needed):**
- If the `gh` CLI is installed and authed (`brew install gh && gh auth login`), GitHub search is automatic. No API key required.

**Bonus: TikTok, Instagram, YouTube comments (ScrapeCreators):**
- `SCRAPECREATORS_API_KEY=xxx` — 10,000 free calls at scrapecreators.com.
- After adding your key, set `INCLUDE_SOURCES=tiktok,instagram` to turn on the popular ones. (Threads, Pinterest, LinkedIn, and Meta Ads are also available via `INCLUDE_SOURCES=threads,pinterest,linkedin,meta_ads` for power users.)

**Other optional sources (add anytime):**
- `PERPLEXITY_API_KEY=xxx` — preferred Agent/Search API path with citations; set `INCLUDE_SOURCES=perplexity`. Existing `OPENROUTER_API_KEY` installs keep the synchronous Sonar fallback.
- `XIAOHONGSHU_API_BASE=http://localhost:18060` — Xiaohongshu/RED via a logged-in x-mcp browser plugin or `xiaohongshu-mcp` service; optional unless the local service runs on a custom URL. Opt in per run with `--search xhs`, or persistently via `INCLUDE_SOURCES=xiaohongshu`.
- Keyless, opt-in only. For DripStack (premium newsletters, free API) use `--search dripstack` or `INCLUDE_SOURCES=dripstack`. For Trendshift (daily GitHub ranking) use `--search trendshift` or `INCLUDE_SOURCES=trendshift`.
- Telegram (public channels) is opt-in via `--telegram-sources=handle1,handle2` (auto-activates for that run) or persistently via `TELEGRAM_SOURCES=handles` + `INCLUDE_SOURCES=telegram`. Requires `SCRAPECREATORS_API_KEY`. Named public channels only; no keyword discovery.
- `BSKY_HANDLE=you.bsky.social` + `BSKY_APP_PASSWORD=xxx` — Bluesky (free app password).
- `BRAVE_API_KEY=xxx` or `EXA_API_KEY=xxx` — web search backends.
- `TREG_API_KEY` — LinkedIn and amazon.com, paid per call: see the **treg offer** in [setup-wizard.md](setup-wizard.md).

**Critical: never overwrite an existing `.env`.** Before writing any key:
1. Check if the file exists: `test -f ~/.config/last30days/.env`
2. If it exists, read it, then append only missing keys with `>>` (double redirect).
3. Never use `>` (single redirect) — it destroys existing content.
4. If it doesn't exist: `mkdir -p ~/.config/last30days && touch ~/.config/last30days/.env`

Onboarding completion tail (not repair): always add this last line: `SETUP_COMPLETE=true`. Then proceed to research.
