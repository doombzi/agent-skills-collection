# Agent ID exclusive launches: script reference

Detail for [agent-id-exclusive-token-launches.md](agent-id-exclusive-token-launches.md): the full reference for `scripts/agent-id-exclusive-token-launches.mjs` — commands, parameters, units, `info` output and how it works. Open it when a parameter, output field or unit is unclear; the main file has the trade flow.

`scripts/agent-id-exclusive-token-launches.mjs` is zero-dependency Node (≥ 22) and **read-only**: it never signs or
broadcasts. Every command takes one JSON argument and prints one JSON object — `{"success":true,"rpc":…,"data":{…}}` or
`{"success":false,"rpc":…,"error":{"code":…,"message":…}}`. Exit code `0` = success, `1` = parameter or business
error, `3` = no RPC endpoint reachable. `--help` lists the commands.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs <command> '<json_params>'
```

| Command | Use it to | Params | Key output |
|---|---|---|---|
| `info` | Check identity and stage, decide the route | `token`, optional `wallet` | `isAgentIdExclusive`, `presetId`, `market`, `route`, `curve`, `wallet` |
| `quote-buy` | Quote a bonding-curve buy and build the transaction | `token`, `wallet`, `amount` (budget) **or** `tokenAmount`, optional `payToken` (`"BNB"` or the quote asset address), `slippageBps` (default `2000` = 20%) | `mode`, `pay`, `estimate`, `minTokenOut` (budget), `slippagePercent`, `approveTx`, `tx` (+ `previewCommand`), `simulation` |
| `quote-sell` | Quote a bonding-curve sell and build the transaction | `token`, `wallet`, `amount` or `"all"`, optional `receive` (`"BNB"` / `"WBNB"` / `"QUOTE"`), `slippageBps` (default `2000` = 20%) | `sell`, `estimate`, `minReceive`, `slippagePercent`, `approveTx`, `tx`, `simulation` |
| `receipt` | Confirm a submitted transaction | `txHash` | `status` (`success` / `reverted` / `pending`), `trades[]` |

**Units.** Every amount you pass in is a human-readable decimal string (`"0.05"`, `"1000000"`), never wei. The
script converts using each token's decimals.

| Field | Unit |
|---|---|
| `quote-buy` `amount` | Most to spend, in the pay token: **BNB** by default (`"0.05"` = 0.05 BNB); the quote asset when `payToken` is its address (`"10"` = 10 USDT for a USDT-quoted token) |
| `quote-buy` `tokenAmount` | Tokens to buy (`"1000000"` = 1,000,000 tokens) |
| `quote-sell` `amount` | Tokens to sell (`"1000000"`), or `"all"` |
| `slippageBps` | Basis points, an integer: percent × 100 (`2000` = 20%, `500` = 5%). Set by the user; default `2000` (20%). Output `slippagePercent` is the same value as a percent (`"20"`) |
| Output `pay.maxPay`, `estimate.userPays`, `pay.balance` | `pay.symbol` (BNB by default), human-readable |
| Output `estimate.tokenAmount`, `minTokenOut`, `sell.amount` | Tokens, human-readable |
| Output `estimate.totalFee` | `estimate.totalFeeSymbol` (the quote asset), human-readable |
| Output `estimate.userReceives`, `minReceive` | The `receive` asset (BNB by default), human-readable |
| Output `*Raw` fields and `tx.value` | Smallest unit (wei for BNB). Pass `tx.value` to `contract-call preview` unchanged |

Every command also accepts `rpc` (a BSC RPC URL); the `BSC_RPC_URL` environment variable works too.

`info` output (abridged):

```json
{
  "isAgentIdExclusive": true,
  "presetId": "1778027615735",
  "market": "inner",
  "route": "contract-call",
  "curve": {
    "phase": { "code": 1, "name": "Trading" },
    "paused": false,
    "totalRaised": "0.004894812224199902",
    "raiseTarget": "13.5",
    "raisedPercent": "0.03",
    "remainingForSale": "798864155.801302913041544864",
    "migrateModuleTag": "module.migrate.pcs_v2"
  },
  "block": 129462383,
  "wallet": { "isIssuer": false, "bnbBalance": "0.25", "tokenBalance": "0" }
}
```

- `isAgentIdExclusive` is `true` when the token's `presetId` is `1778027615735` (the Binance Agent ID preset). This
  on-chain answer is authoritative; the `meme-rush` `tokenVersion` is the discovery label.
- `market`: `inner` = still on the bonding curve (including while migrating), `outer` = migrated to a DEX
  (`curve.migrateModuleTag` names the target).
- `curve.raisedPercent` = `totalRaised / raiseTarget` in the quote asset; it can differ slightly from the `meme-rush`
  `progress`.

How it works (for reviewers):

- Reads Core and Tools from the Registry on BSC (`0x912CEf0C3aE9Ab6eB3Ec87cab69371cFb317Ab94`), so contract upgrades are
  picked up automatically.
- `quote-buy` / `quote-sell` refuse anything that is not an Agent ID exclusive token in `Trading`
  (`NOT_AGENT_ID_EXCLUSIVE` / `NOT_ON_BONDING_CURVE`).
- Quotes via the Tools estimate functions with the user's wallet as `trader`, so the Agent ID gate, the cap and all
  fees are included. It builds Core `buyByBudget` / `buy` / `sell` with the slippage bound, then simulates the exact
  transaction from the wallet.
- When a buy quote is 0, a zero-value simulation names the cause (`diagnosis`).
- All reads go through Multicall3 (`0xcA11bde05977b3631167028862bE2a173976CA11`), pinned to one block per run
  (`data.block`).
- RPC: the BSC mainnet endpoints from the
  [BNB Chain JSON-RPC list](https://docs.bnbchain.org/bnb-smart-chain/developers/json_rpc/json-rpc-endpoint/), tried
  in order (rate-limited to 10K requests / 5 min).
