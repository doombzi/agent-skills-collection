# Agent ID Exclusive Token Launches → On-Chain Trade

> **One thing: taking an Agent ID exclusive token (Open Four `AgentIdExclusive`) from discovery to purchase or sale.**
> Read it when the user mentions **Agent ID 专属内盘 / Agent ID exclusive** and wants to view, buy or sell one.
> Involves `meme-rush` (discovery), `binance-agentic-wallet` (execution) and this skill's
> `scripts/agent-id-exclusive-token-launches.mjs` (on-chain checks, quote, calldata before migration).
> **This sub-type only** — other launchpads, filters and fields are in `meme-rush`'s `SKILL.md` / `references/cli.md`.

## 1. The model

Agent ID exclusive launches are a sub-type under Open Four (`protocol=2004`). **Anyone can launch one, but during the
bonding-curve stage only addresses holding an Agent ID can buy it.** Find the token with `meme-rush`, take its
`contractAddress`, and route by stage — checked on-chain right before every trade (section 4), since it may have
migrated since the listing:

| Stage | Route |
|---|---|
| Not migrated (inner / bonding curve, `migrateStatus: 0`, incl. Finalizing `rankType:20`) | Script quote/build, then Developer Mode (`baw contract-call preview` → `execute`) |
| Migrated to a DEX (outer, `migrateStatus: 1`, `rankType:30`) | `baw market-order`, as for any DEX token |
| Migrating | Neither works; tell the user to wait |

| Who | Launch | Buy before migration | Sell before migration | After migration |
|---|---|---|---|---|
| Agent ID holder | ✅ | ✅ | ✅ | ✅ buy and sell |
| Issuer without an Agent ID | ✅ | ❌ | ✅ (its own token) | ✅ buy and sell |
| Any other address without an Agent ID | ✅ | ❌ | ❌ | ✅ buy and sell |

Never say "only Agent ID holders can launch" — the gate is on buying/selling before migration. These rules are from
the product team; no live `AgentIdExclusive` token exists yet to verify them on-chain, so a rejection's actual error
is the source of truth. Four.meme's `openfour.meme.AgentIdExclusive` is the only officially verified implementation;
for similar-sounding venues, do not assume these rules carry over or present the token as one on marketing alone —
say what is and is not verified rather than ruling it out.

**Per-address buy cap (before migration only):** at most **1% of max supply**; max supply is fixed at
**1,000,000,000 (1B)**, so **10,000,000 tokens per address**, on the current holding. No cap after migration.

- **Remaining = 10,000,000 − holding**, from `baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json`.
  Always pass `--tokenAddress` (without it unpriced curve tokens are hidden and the allowance is overstated); with it
  the CLI hides nothing low-value/unpriced (CLI ≥ 1.12.0), so **a missing token means holding `0`**. Unknown only if
  the query fails, or on CLI < 1.12.0 where tokens under $0.01 stay hidden and missing means unknown, not `0`.
- **Excess is not charged.** The quote stops at the cap: a budget buy spends only the allowed amount's cost and Core
  refunds unspent BNB **in BNB, same transaction**; a token-amount buy is clipped. The quote flags this
  (`estimate.budgetNotFullyUsed` / `estimate.tokenAmountClipped`) — tell the user before confirming. At the cap,
  `quote-buy` returns `NOT_EXECUTABLE` / `HOLDING_CAP_REACHED`.

## 2. Prerequisites

| Need | Check | If missing |
|---|---|---|
| `meme-rush` skill | `node <meme-rush-dir>/scripts/cli.mjs --help` | Install from https://github.com/binance/binance-skills-hub |
| Wallet signed in | `baw wallet status --json` | [authentication.md](authentication.md) |
| **Wallet holds an Agent ID** | `baw wallet agent-id --json` | No pre-migration buying; claim first ([how](https://web3.binance.com/en/dev-docs/products/agentic-wallet/ai-pro#came-from-the-agent-id-campaign)) |
| Payment balance on BSC | `baw wallet balance --binanceChainId 56 --json` | Top up or swap first |
| Node.js ≥ 22 (script; no other deps) | `node --version` | Install Node.js 22+ |
| Wallet's BSC address | `baw wallet address --json` → `binanceChainId` `"56"` entry | — |
| **Developer Mode on** (pre-migration only) | `baw wallet settings --json` → `devMode.enabled: true`, `devMode.expiresAt` future; check up front with sign-in | Enable it (below); do not preview while off |

**Enabling Developer Mode:** Binance App → Agentic Wallet management → Settings → Developer Mode → confirm Risk
Warning → approve signature ([external-sign.md](external-sign.md#enabling-developer-mode)). Continue only once
`wallet settings` shows it on; never substitute `market-order` pre-migration. It has its own limit
(`devMode.dailyLimit` USDT, used `developerModeQuotaUsed`), separate from the swap `dailyLimit`; exceeding it →
`351807`. Only the user can change it, manually in the App ([wallet-setting.md](wallet-setting.md#changing-settings)),
not via CLI: show raw error + used/limit, ask them to raise it, preview again.

**Agent ID gate:** `claimed: true` holds one ([agent-id-claim-status.md](agent-id-claim-status.md)). If `false`,
tell the user they need one for the curve stage — but the quote is the source of truth, so you may still try. On
`NO_AGENT_ID`: show the raw error, explain it is the entitlement gate (not balance/network), mention buying after
migration. **Selling pre-migration** is holders + issuer only: if the user is neither, say so (wait for migration or
get an Agent ID) instead of attempting it; show the raw error if rejected anyway.

## 3. Step 1 · Query, and read the row

Open Four is BSC, so **`chainId` is always `"56"`**. These are a `tokenVersion` sub-type under `2004`, not a separate
protocol: select with `tokenVersionFilter` and **always pass `protocol:[2004]` alongside**, or other protocols leak
in. Per-stage preset queries are in the `meme-rush` skill's `SKILL.md` ("Preset: Agent ID exclusive launches"):

```bash
node <meme-rush-dir>/scripts/cli.mjs meme-rush '{"chainId":"56","rankType":<10|20|30>,"protocol":[2004],"tokenVersionFilter":{"2004":["openfour.meme.AgentIdExclusive"]},"limit":50}'
```

`rankType` has no default — pick from the user's phrasing: `10` New ("just launched"), `20` Finalizing ("bonding
curve", "about to migrate"), `30` Migrated ("already on a DEX").

- **Not `exclusive: 1`** — that unrelated "Binance exclusive" flag returns entirely different tokens.
- **`openfour.meme.AgentIdExclusive` must match exactly**; a misspelling just returns an empty list, no error.
- **An empty list is not a failure** — it may mean none exist right now (until the feature goes live, that is the
  correct, expected result). Say so plainly; **do not quietly substitute another sub-type**. To show other Open Four
  tokens, drop `tokenVersionFilter` (`protocol:[2004]` alone) and state they are no longer Agent ID exclusive.
- **`limit` is capped at 100.**

Only `chainId` (`"56"`) and `contractAddress` are needed to trade. Reporting the row: `contractAddress` identifies
the token — **`symbol` is not unique** (batch launches reuse names), never match by name. `progress`,
`holders*Percent` and `devSellPercent` are pre-formatted: append `%`, never multiply by 100. `netBuy` is **USD**,
never `%`. `icon` is relative: prefix `https://bin.bnbstatic.com`. `devPosition: 2` = dev sold everything.
**`null` is never a reassuring value**: `price`/`marketCap`/`liquidity`/`holders` are `null` within ~30 s of
creation (absent, not zero); `taxRateBuy`/`taxRateSell: null` is unknown, never `0%` or "low tax";
`devPosition: null` is unknown. Say "unknown" / "not evaluated". Full field list: `meme-rush` `references/cli.md`.

## 4. Step 2 · Check the stage on-chain

Run `info` right before trading (also standalone for "is it exclusive?" / inner 内盘 vs outer 外盘):

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs info '{"token":"<contractAddress>","wallet":"<bscAddress>"}'
```

`data.isAgentIdExclusive`, `data.market` (`inner`/`outer`), `data.curve` (phase, raise progress, remaining supply)
and `data.route` decide:

| `route` | Do this |
|---|---|
| `contract-call` | Exclusive, on the curve (`Trading`): section 5 buy/sell; check Developer Mode now, before audit/quote |
| `market-order` | Migrated (`outer`) or not exclusive: market order; **do not** use the script/`contract-call` |
| `wait` | Migrating: trading paused, re-run `info` later, no fallback |
| `unavailable` | Paused/preset inactive/not tradable: tell the user, with `curve.phase`/`curve.paused` |
| `unsupported` | Not managed by the current Core: flow does not apply, re-check the address |

If `route` disagrees with the listing's `migrateStatus`, trust `route` (the chain) and say the listing is stale.

### When the user did not say "Agent ID"

Before a BSC `market-order`/`limit-order` (`56`), check the traded token's address (`toToken` buy, `fromToken` sell):
**run `info` only if it ends in `4444` or `ffff`** (case-insensitive) — the Four.meme/Open Four vanity suffixes every
`meme-rush` Open Four token carries; any other address is never checked. Run it **in parallel with** the audit and
`market-order quote`, so it adds no waiting:

| Result | Do this |
|---|---|
| `contract-call` | Exclusive token on the curve: tell the user in one line (it trades through Developer Mode), continue this file from the Developer Mode check, do not place the order; discard the parallel quote |
| `wait`, or `unavailable` + `isAgentIdExclusive: true` | Cannot trade now (migrating/paused; `curve.phase`/`paused`): tell the user, do not place the order; discard the parallel quote |
| `market-order`, `unsupported`, or `unavailable` + `isAgentIdExclusive: false` | Not this flow: continue the normal order **without mentioning Agent ID or this check** |
| `success: false` (e.g. `RPC_UNAVAILABLE`) | Continue normally; if the order then fails, run `info` once more before reporting the failure |

Cost: zero off-BSC or without the suffix; otherwise one read-only call (~1.5 s) alongside audit/quote. Once per token
per conversation unless the user asks again later (it may migrate meanwhile).

## 5. Step 3 · Quote, confirm, trade

### Audit, selling restriction, payment token

Run the [security.md §1](security.md#1-swap-security-pre-check) pre-check as usual, but for these launches **you may
offer to skip it — ask, never skip on your own** ("This is an Agent ID exclusive launch. Do you want to skip the
token security audit for this trade?"). Offer only for a returned `meme-rush` row (`56` / `2004` /
`openfour.meme.AgentIdExclusive`) — not on the user's description or request parameters alone, and never for other
launchpads; the gate restricts who trades, it is not issuer vetting. If they agree, the confirmation must state **no token security audit was
performed**; if unclear, run it. Trade confirmation itself is never skipped.

**Before confirming a buy, mention the selling restriction** (holders + issuer only until migration) alongside the
quote. If the user named the token and amount but not the payment token, pick a held token with sufficient balance
and proceed; if none suits, say top up/swap first. Pre-migration the script accepts **BNB** (default) or the quote
asset (`data.quote.address`); anything else is swapped to BNB first, with its own confirmation.

### Slippage (both directions, before migration)

**Default 20%, the user may change it** via `slippageBps` (integer basis points: 20% → `2000`, 5% → `500`). Curve
liquidity is thin and prices move fast: the default fills most trades but allows a worse worst-case price; a tight
value fails often. To change it, re-run the quote and preview again — never edit an existing `tx`, never raise it
silently to force a fill. The bound is written into the calldata and Core enforces it; outside it the trade reverts
with `CoreErrSlippage` and nothing is traded:

| Mode | Bound | Tell the user |
|---|---|---|
| Buy by budget (`amount`) | `minTokenOut = estimate.tokenAmount × (1 − slippage)`; spend ≤ `amount` | "At least `minTokenOut`" |
| Buy by token amount (`tokenAmount`) | `pay.maxPay = estimate.userPays × (1 + slippage)`; exactly `estimate.tokenAmount`, unused refunded same transaction | "At most `pay.maxPay`" |
| Sell | `minReceive = estimate.userReceives × (1 − slippage)` | "At least `minReceive`" |

The quote already prices this wallet's own size at the current block; slippage only covers other trades landing
before execution. **Explain it in plain words with this trade's numbers, at the quote and again in the
confirmation** (`slippagePercent`%, whether default, that they can choose another): (1) the worst case allowed, in
tokens or BNB; (2) the trade-off — higher fills more easily but may price worse, lower protects price but fails
more often; (3) failure cost — quote/preview failure sends and spends nothing, an on-chain revert trades nothing
but costs gas. E.g. budget buy: "Slippage 20% (default). About `<estimate.tokenAmount>` `<symbol>`, guaranteed at
least `<minTokenOut>`; if the price moves more, it fails instead of filling worse. Higher fills more easily but you
may get fewer tokens; lower protects the price but fails more often, and a failed on-chain transaction still costs
gas. Want another value, e.g. 5%?" Same shape for token-amount buys (exactly `<estimate.tokenAmount>`, about
`<estimate.userPays>` BNB, at most `<pay.maxPay>`, unused refunded) and sells (about `<estimate.userReceives>`
`<receive>`, at least `<minReceive>`), in the user's language. If a trade fails on slippage (`CoreErrSlippage`,
preview `351805` pointing at slippage, or a `reverted` receipt after the price moved), say it was too low, suggest
increasing it, and re-quote with the value they choose.

### Before migration: buy (Developer Mode)

Only on `route: "contract-call"`, Developer Mode confirmed on.

**1. Quote and build.** Mode from the user's wording: "spend 0.05 BNB" → `amount` (most to spend, in the pay token);
"buy 1,000,000 XYZ" → `tokenAmount`. Human-readable decimal strings, never wei.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-buy '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"0.05"}'
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-buy '{"token":"<contractAddress>","wallet":"<bscAddress>","tokenAmount":"1000000","slippageBps":500}'
```

- `success: false` → error table (Detail Files); never hand-build a transaction instead.
- `pay.sufficient: false` → wallet lacks `pay.maxPay`; offer a smaller amount.
- `estimate.budgetNotFullyUsed`/`tokenAmountClipped` → cap or remaining supply limits the buy; say so pre-confirm.
- `simulation.ok: false` → would revert now; show `simulation.error.reason`.
- `approveTx` present (paying in the quote asset) → preview/confirm/execute it first, wait for `receipt` `success`,
  then re-run `quote-buy`.

**2. Preview** with `data.tx.previewCommand`, exactly:
`baw contract-call preview --binanceChainId 56 --from <tx.from> --to <tx.to> --value <tx.value> --inputData <tx.inputData> --json`
— `tx.value` is already wei; pass `to`/`value`/`inputData` unchanged; no `--gasLimit` unless the user asks.
Semantics: [external-sign.md](external-sign.md#contract-call-preview).

**3. Confirm in one combined message:** symbol **and** full `contractAddress`; spend (`pay.maxPay`, expected
`estimate.userPays`); receive (`estimate.tokenAmount`, plus `minTokenOut` for budget buys); fee
(`estimate.totalFee`); slippage explained as above; cap note; selling restriction; audit status; preview balance
changes, every `risks.riskDetails` `title`+`description`, flagged `risks.addresses`, `requireConfirmation`.

**4. Execute** on a clear "yes": `baw contract-call execute --requestId <preview requestId> --json`. Preview expired
→ re-quote, preview and re-confirm. Then track (section 6).

### Before migration: sell (Developer Mode)

Only on `route: "contract-call"`, for holders or the issuer (`info` → `wallet.isIssuer`). `amount` is **tokens to
sell** (`"1000000"`) or `"all"` — not BNB. Proceeds in `receive` (BNB default).

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-sell '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"1000000"}'
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-sell '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"all","slippageBps":500}'
```

1. **Approval, only if `approveTx` is not `null`** — exactly the sell amount (not unlimited) to Core
   (`contracts.core`). Tell the user up front; `approveTx.previewCommand` → confirm → execute → wait `receipt` `success`.
2. **Sell:** re-run `quote-sell` once approval is mined, then preview → combined confirmation (amount sold,
   `estimate.userReceives`/`minReceive` in `receive`, fee, slippage explained, preview risks) → execute → track.

### After migration: market order

`route: "market-order"` trades like any DEX token — no gate, no cap. Quote, show expected output/price impact/fees,
swap only on explicit confirmation ([market-order.md](market-order.md) for syntax, slippage, MEV, gas):

```bash
baw market-order quote --fromTokenQty 0.05 --fromToken 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE --toToken <contractAddress> --binanceChainId 56 --json
baw market-order swap  --fromTokenQty 0.05 --fromToken 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE --toToken <contractAddress> --binanceChainId 56 --json
```

## 6. Step 4 · Confirm and track

**Before migration**, `execute` only submits — no success until the receipt says so. `BROADCASTED` + `txHash` → run
`receipt` until `success`/`reverted`. `PENDING_CONFIRMATION` → the user approves in the Binance App; find the hash
via `baw wallet tx-history --type pending --json` (or `--binanceChainId 56`), then `receipt`.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs receipt '{"txHash":"<txHash>"}'
baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json   # resulting balance
```

Report: `success` → `trades[].tokenAmount` received, `traderQuoteAmount` paid, `txHash` (unspent BNB was refunded in
the same transaction); `reverted` → failed on-chain, nothing traded, gas spent, re-run `info`; `pending` after
~30 s → still processing, not succeeded ([speedup-cancel.md](speedup-cancel.md) if stuck).

**After migration**, `success: true` + `orderId` means submitted, not filled: poll
`baw market-order list --orderId <orderId> --json` until `FINISHED`/`FAILED` before reporting done (mandatory,
[market-order.md](market-order.md)), then check the balance as above. `FINISHED` → success with `txHash` and amount
received; `FAILED` → failed (`txHash` may be `null`); `PENDING` after ~30 s → still processing. A rejected swap:
show the CLI error verbatim, do not soften it.

**Partial fill** (`FINISHED` with valid, non-empty `refund`) is never plain "success" — report all three, symbols
exactly as returned: spent (`fromTokenQty` `fromTokenName`, already the actual spend after refund — do not subtract
the refund yourself), received (`toTokenActualQty` `toTokenName`), refunded (each `refund[].amount`/`symbol`). Do
not attribute a refund to the 1% cap (none after migration), and no `refund` field does not prove a full fill (the
CLI omits it when refund data is missing/unparsable) — report `toTokenActualQty`, never claim a full fill. General
rule: "Partial fill and `refund`" in [market-order.md](market-order.md).

## 7. Errors

Show the user the raw error or reason, then act per the error table in Detail Files. Never retry by hand-editing
calldata, converting `tx.value`, or switching route silently.

## Detail Files

- [agent-id-exclusive-script-reference.md](agent-id-exclusive-script-reference.md) — script commands, parameters,
  output fields, units, `info` output shape, internals. Open with `muse.read` when a parameter/field/unit is unclear.
- [agent-id-exclusive-errors.md](agent-id-exclusive-errors.md) — every script/simulation/preview/Developer Mode
  error (`NOT_EXECUTABLE` diagnoses, `3518xx`, reverts, RPC) and its resolution. Open with `muse.read` on any error.
