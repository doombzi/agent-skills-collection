# Claude Code Modal Flow

Detail for [setup-wizard.md](setup-wizard.md). Use only when the host has WebSearch and AskUserQuestion. Shared rules there — first-run detection, Research Continuation Override, cookie/setup mechanics, ScrapeCreators outcomes, source opt-in, and the treg offer — govern this flow; this file holds the modal sequence and its exact wording.

Follow these steps in order unless the Research Continuation Override routes a waiting topic directly to research: (1) welcome (built into the setup modal) → (2) setup modal → (3) run setup if chosen → (4) ScrapeCreators offer modal → (5) source opt-in modal → (5b) treg offer modal → (6) first-topic picker. Start at step 1.

**Step 1 - Welcome.** The welcome pitch lives inside the Step 2 setup modal's question text, the only always-visible surface. Do not run a separate `--welcome` command in this modal flow; go straight to Step 2.

**Step 2 - Welcome + setup choice (one modal).** Call AskUserQuestion with exactly this question and these options, reproducing the question verbatim including the welcome pitch on the first lines:

Question:
"Welcome to /last30days! I research any topic across Reddit, X, YouTube, TikTok, Digg, arXiv, Techmeme, HN, Polymarket & more - pulling what people actually said in the last 30 days.

How would you like to set up?"

Options:
- "Auto setup (~30s)" - description: "Scan browser cookies for X + install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, Yahoo Finance. Reddit/HN/Polymarket/GitHub/Web work out of the box. Add TikTok + Instagram after via ScrapeCreators (10k free calls)."
- "Manual setup" - description: "Show me each source and credential to configure by hand."
- "Skip for now" - description: "Just the free no-setup sources: Reddit (with comments), HN, Polymarket, GitHub, Web."

**Step 3 - Run setup based on the choice.**

**Skip for now:** write `SETUP_COMPLETE=true` and `BROWSER_CONSENT=false` to `~/.config/last30days/.env` (preserve other keys, replace an existing consent marker, create the file with mode `0600` if absent) so the wizard does not re-fire on every subsequent run and later runs keep browser reads disabled. Run no `setup` command — the always-on sources (Reddit, HN, Polymarket, GitHub, Web) need no setup. If the invocation already includes a topic, research it immediately, then resume Step 4 (and Step 5 if a key is saved) in the same run after the findings, then Step 5b; Step 6 stays skipped because the topic was supplied. Otherwise continue to Step 6, then resume Step 4, Step 5 (if a key is saved), and Step 5b after that first report.

**Auto setup:** get cookie consent first, per **Cookie consent and setup mechanics** in [setup-wizard.md](setup-wizard.md): resolve recorded consent, and only if that does not grant it, call AskUserQuestion with that section's consent question and these options (give each option the description shown):
- "Yes - X cookies + all CLIs" - description: "Read x.com cookies for X/Twitter search AND install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance." Run the Yes branch in [setup-wizard.md](setup-wizard.md), then take the root Reddit session offer route and ask its one question.
- "Skip X - just the CLIs" - description: "No cookie reads. Still installs yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance." Run the Skip/no X branch in [setup-wizard.md](setup-wizard.md), then take the root Reddit session offer route. If the invocation already includes a topic, research it now (`--no-browser-cookies` if Reddit got a no), then resume Step 4 (and Step 5 if a key is saved) in the same run after the findings, then Step 5b; Step 6 stays skipped because the topic was supplied.
- "xAI API key for X instead" - description: "Use an api.x.ai key for X search (no cookie read), plus install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance." Run the xAI branch in [setup-wizard.md](setup-wizard.md).

After consented setup, apply the extras-host X login and macOS permission remediation in [setup-wizard.md](setup-wizard.md) where they apply.

**Manual setup:** follow the **Manual Setup Guide** in [setup-manual-repair.md](setup-manual-repair.md) instead of the Auto branch (the guide writes `SETUP_COMPLETE=true` itself), then run Step 5b and continue to Step 6.

**Step 4: ScrapeCreators offer.** Every first run, unless the Research Continuation Override already started a waiting topic (then this is the deferred resume after the findings). Show the ScrapeCreators terms in [setup-wizard.md](setup-wizard.md) as plain text, run `which gh` via Bash silently and store it as gh_available, then call AskUserQuestion:
Question: "Want to add TikTok and Instagram? The key also spends credits on Reddit search below 5, YouTube search below 3, and transcript rescue. Set LAST30DAYS_YT_SC_MIN_ITEMS=0 for empty-only YouTube search."
Options:
- "ScrapeCreators via GitHub (recommended - most free calls)" - description: "Opens GitHub - we copy your code to your clipboard automatically, so you just paste it (Cmd+V), ~20-30s. Grants the full 10,000 free calls - more than the web signup." Run the two-command GitHub signup in [setup-wizard.md](setup-wizard.md) and handle its outcomes there.
- "Open scrapecreators.com (Google sign-in)" - run `open https://scrapecreators.com` via Bash, then ask them to paste the API key. Write `SCRAPECREATORS_API_KEY={key}` to `~/.config/last30days/.env`.
- "I have a key" - accept the key, write it to `.env`.
- "Skip for now" - proceed without ScrapeCreators. TikTok/Instagram, paid Reddit/YouTube backfill, and transcript rescue stay off; free sources and Reddit comments still work.

**Step 5: Source opt-in.** Only if a ScrapeCreators key was saved, not if skipped. Show the source opt-in text in [setup-wizard.md](setup-wizard.md) as plain text, then call AskUserQuestion:
Question: "Which ScrapeCreators sources?"
Options:
- "TikTok + Instagram + all comments (recommended)" - the default in [setup-wizard.md](setup-wizard.md); append its recommended `INCLUDE_SOURCES` line and confirm as stated there.
- "Everything (also Threads + Pinterest)" - append its everything `INCLUDE_SOURCES` line and confirm as stated there.

**Step 5b: treg offer.** Show the **treg offer** text in [setup-wizard.md](setup-wizard.md), then call AskUserQuestion: Question: "Sign in to treg with GitHub for LinkedIn and Amazon?" Options: "Sign in with GitHub" (run its yes steps) and "Skip for now" (its skip rule).

**Step 6: First-topic picker.** Once `SETUP_COMPLETE=true` is written, call AskUserQuestion:
Question: "What do you want to research first?"
Options:
- "Claude Code vs Codex" - tech comparison
- "Sam Altman" - person in the news
- "Warriors Basketball" - sports
- "AI Legal Prompting Techniques" - niche/professional
- "Type my own topic"

If the user picks an example, run research with it. If "Type my own", ask what they want. If the user already supplied a topic with the command (e.g. `/last30days Mercer Island`), skip this picker and use their topic directly.

**End of first-run wizard.** Everything in this Modal Flow only runs on first run. If `SETUP_COMPLETE=true` exists, skip all of it — no welcome, no modals, no topic picker — and go straight to research (Parse User Intent).
