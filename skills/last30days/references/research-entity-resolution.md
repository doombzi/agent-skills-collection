# Entity resolution detail

Detail for `research-runbook.md` Step 0.5 and the comparison part of Step 0.55. Open before resolving X handles, a ticker or company, GitHub user or repo, a Trustpilot domain, a working person's identity flags, or per-entity comparison targeting. The flag table below decides which flags apply; the sections after it hold how to resolve each one. The Amazon and Meta Ads rows are decided in `research-source-lanes.md`.

## Flag table (Step 0.5)

Resolve every applicable flag; do not stop after the first. Apply the `--days` and `--as-of` window to each entity, using sources from that period for historical handles and communities.

| Flag | Applies when |
|---|---|
| `--x-handle={handle}` | X is active and the topic is a person, brand, product, or creator with an X presence (Section A) |
| `--official-site={domain}` | Company, product, or service site; live homepage links can fill `--x-handle` and `--github-user` |
| `--no-x-handle="{reason}"` | X is active, the topic is entity-shaped, and no first-party X account was found |
| `--x-related={h1,h2,...}` | X is active and the topic has associated entities: founders, commentators, spouse, collaborators, media handles |
| `--ticker="{SYMBOL}:{Company}"` | Topic is a listed company, a person who leads one, or a product or subsidiary of one (Section B) |
| `--company="{Name}:{site}"` | A person's company or a product's maker, listed or not (Section B) |
| `--jobs-board={URL}` | A search showed its job board (Section B) |
| `--employer="{Name}[:{domain}]"` | The user named a working person's employer, current or recent; never for a famous figure |
| `--linkedin={URL}` | The user supplied the person's LinkedIn URL; trusted as their identity |
| `--linkedin-candidate={URL}` | A profile URL you found; never `--linkedin` |
| `--email={address}` | The user supplied an email; a work domain anchors identity, a personal one only drives the LinkedIn lookup |
| `--github-user={user}` | Topic is a person who ships code: developer, engineer, CEO-who-codes, researcher (Step 0.5b) |
| `--github-repo={owner/repo}` | Topic is a product, project, or open-source tool (Step 0.5c) |
| `--trustpilot-domain={domain}` | Topic is a company, brand, or service and `--diagnose` reports `trustpilot_can_run`; the flag also activates the opt-in Trustpilot source (Step 0.5d) |
| `--amazon-query={keyword}` | Recent buyer sentiment would materially inform the report and `--diagnose` reports a non-null `amazon_backend`; keyword is brand-plus-category (`Weber grill`); on a person topic only for a product they make or sell, keyed to that product; also add `amazon` to `--search` (Step 0.5e) |
| `--meta-ads-page={page_id}` | Name-based advertiser resolution picked the wrong company, or the brand advertises only under product-line page names; accepts a numeric Ad Library page id or an Ad Library URL with `view_all_page_id`, never a facebook.com vanity URL; also add `meta_ads` to `--search` (Step 0.5f) |
| `--subreddits={sub1,sub2,...}` | Always; almost every topic has active Reddit communities (Step 0.55) |
| `--tiktok-hashtags={h1,h2,...}` | Always; inferred from the topic (Step 0.55) |
| `--devto-tags={t1,t2}` | Tech topics: 1-3 lowercase tags (`claudecode,ai`); enables dev.to (Step 0.55) |
| `--tiktok-creators={c1,c2,...}` | Creator, influencer, or brand topics (Step 0.55) |
| `--ig-creators={c1,c2,...}` | Named feeds; add `--ig-creator-feed` for photos/carousels (Step 0.55) |
| `--web-backend {backend}` | Explicit user request only; otherwise automatic selection, including non-Latin topics; API backends require their resolved credential |
| `--web-backend parallel-mcp` | Only when the user asks to use Parallel Search MCP; it sends the search objective and queries to `https://search.parallel.ai/mcp`, never selected automatically; anonymous use sends no authorization header, an existing `PARALLEL_API_KEY` is sent as Bearer auth |
| `--auto-resolve` | Fallback: WebSearch is available but Step 0.55 could not resolve everything cleanly |

## Working person

Pass `--employer` (current, full name), `--linkedin`, and `--email` only as the user gave them, never asked for. `--employer` starts a person run: it drops name-only evidence and reads the employer bio and LinkedIn. For a company the person leads, use `--company`, not `--employer`.

- Name alone: pass `--person` and search `<name> linkedin`. A profile URL you found goes in `--linkedin-candidate`, never `--linkedin` (that flag is only for a URL the user supplied, trusted as their identity).
- Never import handles or employers from an uncertain profile.
- A former employer goes in the plan, not a flag: a full-name anchor (`Weber Grills`, not `Weber`), a `former_company` subquery, labeled former. No Amazon lane for its products.
- Background keeps a page only when the full name and a verified anchor share a passage.

## Section A: X handles

Run only when `ACTIVE_SOURCES_LIST` contains `x` and the topic could have its own X account: people, creators, brands, products, tools, companies, communities (for example "Dor Brothers", "Seedance"). If X is not active, skip without prompting.

**Restrict X searches with the tool's domain filter, not `site:x.com` (often ignored).** Use the domain parameter (Claude Code WebSearch: `allowed_domains: ["x.com", "twitter.com"]`); without one, keep only x.com and twitter.com URLs. No x.com URLs means the search failed: rephrase and retry.

**The engine checks this step:** a hosted run whose plan searches `x` for an entity-shaped topic exits 2 without `--x-handle` or `--no-x-handle="{reason}"`. Use the latter only after both lookups below come up empty.

**1. Primary handle** (the entity itself):

- Company, product, or service: pass `--official-site={domain}`. Live runs read the site's X and GitHub links. For a past cutoff, pass the accounts used then.
- Otherwise, or when the site links no X account: `WebSearch("{TOPIC} on X", allowed_domains: ["x.com", "twitter.com"])`.

**2. Company or founder handle.** This mapping is bidirectional:

- Topic is a person: resolve their company's X handle. A CEO's story is inseparable from their company's story.
- Topic is a product or company: resolve the founder or creator's personal X handle, which often has the most candid, high-signal content.

Search `WebSearch("{TOPIC} company CEO", allowed_domains: ["x.com", "twitter.com"])` for a person, or get the founder's name from news first and search `WebSearch("{FOUNDER_NAME} {TOPIC} founder", allowed_domains: ["x.com", "twitter.com"])` for a product. Handles often omit the name (TypeSafe's Diogo Almeida is @CompleteSkeptic), so take it from evidence: an `x.com/{handle}/status/...` result titled "{Name} on X", or a "{Name} (@handle)" mention. Examples: Sam Altman to @OpenAI, Dario Amodei to @AnthropicAI, OpenClaw to @steipete (Peter Steinberger), Paperclip to @dotta, Claude Code to @alexalbert__.

**3. Related handles.** Take 1-2 people or entities closely associated with the topic (spouse, collaborator, band member), plus 1-2 prominent commentator or media handles that regularly cover it: `WebSearch("{RELATED_PERSON_OR_ENTITY} on X", allowed_domains: ["x.com", "twitter.com"])`. Commentators are music accounts (@PopBase) for an artist, tech media (@TechCrunch) for a CEO, category reviewers for a product.

Take handles from `x.com/{handle}` profile URLs, "{Name} (@handle)" mentions, and "Follow @handle" lines. Skip fan, parody, and news accounts; prefer a verified account, one the official site links, and consistent naming (@thedorbrothers, not @DorBrosFan).

Pass handles without @: `--x-handle={handle}` and `--x-related={h1},{h2},{company},{commentators}`. Examples: Kanye West is `--x-handle=kanyewest --x-related=travisscott,PopBase,HotFreestyle`; Sam Altman is `--x-handle=sama --x-related=OpenAI,TechCrunch`. Related handles get weight 0.3 so they do not crowd out the primary entity.

@grok is xAI's AI on X. Cite it as "per Grok's AI analysis of [topic]", never as an independent human commentator.

Skip this section when the topic is clearly a generic concept, not an entity ("best rap songs 2026", "how to use Docker", "AI ethics debate"); when the topic already contains @ (the user provided the handle); at `--quick` depth; or when neither the official site nor an X-restricted search found a first-party account (pass `--no-x-handle="{reason}"`).

Store `RESOLVED_HANDLE = {handle or empty}` and `RESOLVED_RELATED = {comma-separated handles or empty}`.

## Section B: ticker, company, jobs board

When the topic is a company, a person who leads one, or a product or subsidiary of a listed company, find the company's ticker in the pre-engine isolated web search dispatch and pass `--ticker="SYMBOL:Company"` (Waymo: `--ticker="GOOGL:Alphabet"`), folding the question into a planned search. Pass it only when sources agree the company is listed and trading: not a filed-but-unlisted ticker or one unconfirmed site. A person leading two companies gets both (`--ticker="TSLA:Tesla,SPCX:SpaceX"`). When unsure or not listed, pass nothing.

For a person who leads or founded a company, or a product of one, pass `--company="Name:site"`, the site being its homepage (Palmer Luckey: `--company="Anduril:anduril.com"`), listed or not. It can confirm a `--linkedin-candidate`, so never take it from that profile.

When a search shows the company's job-board URL on Greenhouse, Ashby, Lever, Workable, SmartRecruiters, or Workday, pass `--jobs-board={URL}`; when unsure, pass nothing.

## Step 0.5b: GitHub username (person topics)

Mandatory when the topic is a person (developer, creator, CEO, founder, engineer, researcher) and WebSearch is available. Resolve GitHub independently of the X handle. Without `--github-user={handle}`, GitHub search is a keyword match across all of GitHub (typically 5-10 thin unrelated items) instead of person mode scoped to `user:{handle}` (commits, PRs, releases, top-starred repos, READMEs).

Run `WebSearch("{TOPIC} github profile", allowed_domains: ["github.com"])`. Take the username from a `github.com/{username}` URL whose bio or pinned repos match the person (common names return several profiles), and pass `--github-user={username}` without @. Example: Peter Steinberger is `steipete`.

Skip when the topic is clearly not a person (products, concepts, events); when the user already specified `--github-user`; at `--quick` depth; or when WebSearch shows no GitHub profile for this person (report "no GitHub handle found for this person" and proceed without the flag rather than fabricating one).

Store `RESOLVED_GITHUB_USER = {username or empty}`.

Checkpoint for person topics above `--quick`: before the engine command you must have both `RESOLVED_HANDLE` and `RESOLVED_GITHUB_USER`, or an explicit "no X account" or "no GitHub profile" note. The command includes both `--x-handle={handle}` and `--github-user={handle}` when resolved. Showing only one is a Step 0.5 regression.

## Step 0.5c: GitHub repo (product or project topics)

If the topic looks like a product, tool, or open-source project (not a person), resolve its GitHub repo for project-mode search: `WebSearch("{TOPIC} github repo", allowed_domains: ["github.com"])`. Take `owner/repo` from `github.com/{owner}/{repo}` URLs and pass `--github-repo={owner/repo}`; for "X vs Y" pass both (`--github-repo=openclaw/openclaw,paperclipai/paperclip`). Project mode fetches live stars, READMEs, releases, and top issues.

Skip when the topic is a person (use `--github-user` instead), has no GitHub presence (not a software project), or WebSearch shows no GitHub repo for it.

Store `RESOLVED_GITHUB_REPOS = {comma-separated owner/repo or empty}`.

## Step 0.5d: Trustpilot domain (company, brand, service)

**Availability first.** Do this only when `--diagnose` reports `trustpilot_can_run: true` (a fresh `trustpilot-pp-cli` session or a cached company record; the engine never opens a browser, so otherwise the lane skips). When it is false, skip: no lookup, no flag. Also skip for a person, event, or abstract concept, or when `EXCLUDE_SOURCES=trustpilot` is set.

Trustpilot pages are keyed by domain (`www.thriftbooks.com`), not company name; a bare name 404s. Passing `--trustpilot-domain` (or a per-entity `trustpilot_domain` in `--competitors-plan`) activates the opt-in source for that run without `INCLUDE_SOURCES=trustpilot`.

You usually already have the domain: Step 0.55 item 6 fetches the official site, so capture the bare hostname there. Otherwise one lookup covers it: `WebSearch("{TOPIC} official site")`. Pass `--trustpilot-domain={domain}` (for example `--trustpilot-domain=www.thriftbooks.com`).

The flag is used verbatim and bypasses the engine's brand-shape gate, so it also unlocks Trustpilot for multi-word company names ("Stanley Steemer carpet cleaning"). For comparisons, put a per-entity `trustpilot_domain` in each peer entity's `--competitors-plan` entry; the main topic's domain must ride the outer `--trustpilot-domain` flag (the engine does not read a main-topic entry out of the plan).

A miss is not fatal. Without the flag, the engine resolves name to domain itself via the CLI's search only when Trustpilot is already active (`INCLUDE_SOURCES=trustpilot` or `--search` includes it); a headless `--auto-resolve` hint is verified but does not activate the source. Resolve the flag when the domain is in hand or the company name is ambiguous (lookalike or same-named companies): an explicit domain is the only way to guarantee the right company and turn the source on.

Store `RESOLVED_TRUSTPILOT_DOMAIN = {domain or empty}`.

## Comparison per-entity resolution (Step 0.55)

For "X vs Y" or "X vs Y vs Z", resolve these lookup types for each entity:

1. Project X handle: the project's official or primary X account.
2. Project GitHub repo: `owner/repo` format (for example `openai/openai-python`).
3. Founder or maintainer X handle: the person or team behind the project.
4. Relevant subreddits: project-specific (for example `r/openclaw`) and general-category (for example `r/LocalLLaMA`).
5. Trustpilot domain, for a company, brand, or service and only when `trustpilot_can_run`: peers carry it as `trustpilot_domain` in their `--competitors-plan` entry, the main topic via the outer `--trustpilot-domain` flag (either pin auto-activates Trustpilot for the run).

A 3-way comparison is up to 12 lookups (3 entities x 4 core types). Batch them into 3-4 WebSearch calls by combining entities per query; do not fire one search per entity per type (that produces 12 searches and burns 90 seconds). Example batching for "OpenClaw vs Hermes vs Paperclip":

```
WebSearch("OpenClaw Hermes Paperclip github repos AI coding agent")
WebSearch("OpenClaw Hermes Paperclip founders twitter X handles")
WebSearch("OpenClaw Hermes Paperclip reddit subreddits community")
```

After resolving, display all lookups per entity in the Resolved block before running the engine:

```
Resolved (comparison):
- OpenClaw: X @openclawai | GitHub openclaw/openclaw | Founder @steipete | Reddit r/openclaw, r/AI_Agents
- Hermes: X @hermesagent | GitHub nousresearch/hermes | Founder @NousResearch | Reddit r/hermesagent, r/LocalLLaMA
- Paperclip: X @paperclipai | GitHub dotta/paperclip | Founder @dotta | Reddit r/OpenClawInstall
```

The visible per-entity Resolved block, all lookup types each, is the observable check that Step 0.55 happened for this comparison. One that lists only the project handles, with no founders or GitHub repos, is a Step 0.55 regression.

For non-comparison queries, resolve communities and handles for the single topic; merging list logic does not apply.

## Step 0.55 worked examples

| Topic | WebSearches needed | Reddit subs | TikTok hashtags | TikTok creators | IG creators | YT queries |
|---|---|---|---|---|---|---|
| Kanye West | 2 (subreddit + BULLY news) | `Kanye,WestSubEver,hiphopheads,Music` | `kanyewest,ye,bully` | inferred: `kanyewest` | inferred: `kanyewest` | `kanye west bully review,kanye west bully reaction` |
| Sam Altman vs Dario | 2 (subreddit + AI CEO news) | `artificial,MachineLearning,OpenAI,ClaudeAI` | `samaltman,openai,anthropic` | skip: CEOs don't TikTok | skip: CEOs don't Reel | `sam altman interview 2026,dario amodei interview 2026` |
| Tella (SaaS) | 2 (subreddit + Tella news) | `SaaS,Entrepreneur,screenrecording,productivity` | `tella,tellaapp,screenrecording` | search: `tella screen recorder TikTok` | inferred: `tella.tv` | `tella screen recorder review,tella tutorial` |

TikTok hashtag examples: "Kanye West" to `kanyewest,ye,bully`; "Claude Code" to `claudecode,aiagent,aicoding`.

