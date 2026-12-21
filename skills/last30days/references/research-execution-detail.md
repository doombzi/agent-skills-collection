# Plan, execution, and output detail

Detail for `research-runbook.md` Steps 0.75, 1, 2, and 2.5. Open when writing a query plan (source rules, anchors, Polymarket hints, collision-prone names), when the user passes non-default engine options, when reading YouTube, TikTok, or Instagram items, or when formatting the saved-file appendix.

## Query plan example

```json
{
  "intent": "breaking_news",
  "freshness_mode": "strict_recent",
  "cluster_mode": "story",
  "subqueries": [
    {
      "label": "primary",
      "search_query": "kanye west",
      "ranking_query": "What notable events involving Kanye West happened in the last 30 days?",
      "sources": ["reddit", "x", "hackernews", "youtube", "tiktok", "instagram"],
      "weight": 1.0
    },
    {
      "label": "album",
      "search_query": "kanye west bully album",
      "ranking_query": "How was Kanye West's BULLY album received?",
      "sources": ["youtube", "reddit", "tiktok", "instagram"],
      "weight": 0.8
    },
    {
      "label": "reactions",
      "search_query": "kanye west bully review reaction",
      "ranking_query": "What are the reviews and reactions to Kanye West's BULLY?",
      "sources": ["youtube", "tiktok", "reddit"],
      "weight": 0.6
    }
  ]
}
```

## Disambiguation examples

Anchor collision-prone names with a specific named entity resolved in Step 0.5 or 0.55, in every subquery and in the `ranking_query`:

- `"kevin rose digg founder"`, not `"kevin rose"` (collides with Kevin Warsh, Leon Rose, Kevin Hart). Ranking: `"What has Kevin Rose, founder of Digg, been doing in the last 30 days?"`, not a bare `"...Kevin Rose..."`.
- `"lan xuezhao basis set ventures"`, not `"lan xuezhao"` (collides with "Lanzhou" food, cdrama edits).
- `"trevin chow compound engineering"`, not `"trevin chow"` (collides with Trevin Wax, Trevin Brown).
- `"tella screen recording"`, not `"tella"` (a soccer player).

Globally unambiguous names (Kanye West, Nvidia, Peter Steinberger/OpenClaw) need no anchor.

## Query plan source rules in full

- **Primary subquery: include every applicable source from `ACTIVE_SOURCES_LIST`.** Preserve X whenever it is active; keep active Reddit and YouTube. Never add unavailable sources. Leave out only `grounding`, `corpus`, and `perplexity` (engine-attached), `amazon` and `meta_ads` (via `--search`, Steps 0.5e and 0.5f), and explicit omissions.
- Name `linkedin` only for professional topics (company, working person, industry, tech); if it is on only via treg, unnamed means off.
- For a company or the person who leads it, name `jobs` (unlisted) in the primary subquery plus top-level `jobs_queries`: 2-4 product or team terms, not the company name.
- Above quick depth, an unplanned source is added to the primary subquery if runnable (skip Trustpilot when `trustpilot_can_run` is false). Explicit exclusions win.
- To skip digg, arxiv, techmeme, news_rss, bluesky, truthsocial, stocktwits, linkedin, dripstack, trendshift, devto, v2ex, juejin, bilibili, douyin, weibo, zhihu, fxmacrodata, telegram, trustpilot, or podcasts, omit it throughout the plan and set top-level `"omit_sources"` to those names (for example `"omit_sources": ["arxiv"]`). Honor user requests.
- Available sources come from `ACTIVE_SOURCES_LIST`, normally reddit, x, youtube, podcasts, tiktok, instagram, hackernews, and polymarket; omit inactive ones. Optional sources include bluesky, truthsocial, threads, and pinterest. Grounding requires a Brave, Exa, or Serper key; Digg requires `digg-pp-cli` on PATH.
- For explicit FXMacroData requests add `fxmacrodata` to `--search` (keyless USD, otherwise `FXMACRODATA_API_KEY`). Add `v2ex` for Chinese developer discussion and `juejin` (掘金) for articles. On explicit request include `bilibili` (哔哩哔哩), `douyin` (抖音), `weibo` (微博), or `zhihu` (知乎) in the full `--search` list.

## Identity anchors and Polymarket hints

For collision-prone people, set `"person_identity_anchors"` to bare verified org names (`["Digg"]`); for an org whose first word also names others, use its full name (`["Pace Capital"]`, never a descriptor like `Stripe payments`). Evidence must name one anchor; only the X subject is exempt.

For Polymarket, set `"polymarket_hints": {"kind": ..., "aliases": [...], "related": [{"name": ..., "relation": ...}]}` when you know the subject. `kind` is team, company, person, product, or other; `team` keeps its title odds even when low. `aliases` name the same subject (Formula 1 to "F1", Claude Code to "Claude"). `related` lists people or products tied to it right now (`relation` player, person, or product, for example the Warriors' stars and current rookie); they count only when leading a race. Unsure who? Check the Step 0.55 WebSearch. At most 5 of each.

## Engine options passed through from the user

- `--days=N`: look back N days instead of 30 (for example `--days=7` for a weekly roundup). `--lookback-days=N` is the same flag under its explicit name.
- `--as-of=YYYY-MM-DD`: end date for the lookback window; `--days` counts back from this date instead of today.
- `--quick`: faster, fewer sources (8-12 each). Default: balanced (20-30 each). `--deep`: comprehensive (50-70 Reddit, 40-60 X).
- `--register={default,exec,dev,creator,eli5}`: apply a named audience template to the standard single-topic brief. Pass the flag through to the engine; do not treat its value as topic text. Registers do not apply to JSON, discover, drill, library, or comparison output.
- `--max-results=N`, `--max-per-source=N`, `--max-source-fetches=N`: raise the ranked-pool, per-stream, and per-source fetch caps on high-volume topics where the defaults under-cover (see issue #716).
- `--verify-freshness` / `--no-verify-freshness`: re-check source-grounded claims after research, or explicitly disable that check.
- `--synthesis-file=PATH`: Markdown synthesis to embed in `--emit=html` output (HTML-as-deliverable flow).
- `--publish-password=PASS`: shared password for `--publish-html` / `--publish`; prefer `LAST30DAYS_PUBLISH_PASSWORD` in the environment so the secret never appears in process lists.
- `--debug`: enable HTTP debug logging (troubleshooting only).
- `--store`: persist ranked findings to the SQLite research store.
- `--polymarket-keywords="kw1,kw2"`: disambiguate Polymarket for ambiguous single-token topics ("Warriors" to `nba,gsw,golden-state`).

## Reading engine output items

**YouTube** items look like `**{video_id}** (score:N) {channel_name} [N views, N likes]`, then a title, URL, **transcript highlights** (pre-extracted quotable excerpts), and an optional full transcript in a collapsible section. Quote the highlights directly. Top comments (default-on once a ScrapeCreators key is set; suppress via `EXCLUDE_SOURCES=youtube_comments`) show how viewers reacted: quote them too, with their like counts. Attribute transcript quotes to the channel and comment quotes to the commenter, and count both in your synthesis and stats block.

**TikTok** items look like `**{TK_id}** (score:N) @{creator} [N views, N likes]`, followed by a caption, URL, hashtags, and an optional caption snippet. Count them and include them in your synthesis and stats block.

**Instagram Reels** items look like `**{IG_id}** (score:N) @{creator} (date) [N views, N likes]`, followed by caption text, URL, and an optional transcript. Count them and include them in your synthesis and stats block. Instagram provides a unique creator and influencer perspective; weight it alongside TikTok.

## Saved-file appendix format example

```
## WebSearch Supplemental Results

- **Flowtivity** (https://example.com/openclaw-vs-paperclip) — Side-by-side OpenClaw vs Paperclip framework comparison; concludes Paperclip solves coordination, OpenClaw solves execution.
- **Rahul Goyal** (https://example.org/hermes-review) — Honest three-way review: start with Hermes for simplicity, OpenClaw for tinkering, Paperclip only if running multiple agents.
- **Eigent** (https://example.net/openclaw-vs-hermes) — Feature-by-feature OpenClaw vs Hermes for founders; Hermes wins on self-improving skills, OpenClaw on ecosystem breadth.
```

Each bullet is `- **{Publisher}** ({url}) — {1-2 sentence excerpt of what you found}`. Publisher is the site name or author; the url is the article's verbatim URL, so later readers and runs can link it. Keep each bullet on one line with no sub-bullets.
