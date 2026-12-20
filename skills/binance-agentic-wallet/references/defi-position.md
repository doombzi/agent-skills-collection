# `defi position` — Response Structure and Reading Guide

Detail for interpreting `defi position` output. The `--refresh` rule, post-trade verification flow, and display rules in [defi.md](defi.md) apply.

Query the user's DeFi positions across all supported protocols. The response is hierarchical: **Protocol → Pool → PositionCollection → Position → Token**.

```bash
baw defi position [--address <address>] [--binanceChainId <binanceChainId>] [--defiProtocolId <defiProtocolId>] [--refresh] --json

baw defi position --json                                    # all positions, connected wallet
baw defi position --defiProtocolId protocol_abc --json     # one protocol
baw defi position --refresh --json                         # only on explicit refresh request / post-trade flow
```

| Parameter | Required | Description |
|---|---|---|
| `--address` | No | Query a specific address (defaults to the user's wallet address) |
| `--binanceChainId` | No | Filter by chain ID |
| `--defiProtocolId` | No | Filter by DeFi protocol ID (e.g. `protocol_abc`, `protocol_xyz`) |
| `--refresh` | No | Force-refresh, skipping cache. **Never the default** — when it may be passed, and its rate limit, are in [defi.md](defi.md). |

## Response structure (4-layer hierarchy)

```
Response
└── deFiTotalValue  (USD total across all protocols)
└── deFiProtocolVOList[]                       ← Protocol layer
    ├── binanceChainId / protocolId / defiProtocolId / protocolName
    ├── protocolTotalValue
    ├── healthRiskThresholds  (JSON string with health-factor color thresholds for Lending)
    └── poolList[]                              ← Pool layer
        ├── bnPoolId / poolCa / poolType / poolTemplateCode
        ├── poolDetail  (feeTier, spokeName, vaultName, etc — varies by poolType)
        └── positionCollectionList[]            ← PositionCollection layer
            ├── positionCollectionId / positionCollectionTotalValue
            ├── positionCollectionDetail  (healthRate for Lending, collectionDisplayName)
            └── positionList[]                   ← Position layer
                ├── positionId / underlyingAssetName / underlyingAssetId
                ├── assetType  (null / "locked" / "farming")
                ├── investmentIds[]
                ├── positionDetail  (nftId, tickLower, tickUpper, unlockTime, ...)
                └── tokenList                    ← Token layer (grouped by type)
                    ├── supply: TokenVO[]
                    ├── borrow: TokenVO[]
                    └── reward: TokenVO[]
```

## Field reference

| Layer | Key fields | What they mean |
|---|---|---|
| Protocol | `protocolId` | Chain + version unique (e.g. `bsc_protocol_abc`, `bsc_protocol_xyz`) |
| Protocol | `defiProtocolId` | Cross-chain protocol group (e.g. `protocol_abc`, `protocol_xyz`) |
| Pool | `poolType` | `Lending` / `Liquidity Pool` / `Farming` / `Locked` / `Staked` / `Yield` / etc. |
| Pool | `poolTemplateCode` | Drives client rendering (e.g. `Concentrated_Liquidity_V3`, `Lending_Hub_Spoke`) |
| PositionCollection | `positionCollectionDetail.healthRate` | Lending account health factor (only for `poolType=Lending`) |
| Position | `assetType` | `null` for normal, `"locked"`, or `"farming"` |
| Position | `tokenList.supply` / `borrow` / `reward` | Tokens grouped by direction |
| Position | `positionDetail.tickLower/tickUpper` | LP V3/V4 price range as raw ticks (no auto-conversion) |
| Position | `positionDetail.unlockTime` | Lock-end timestamp (seconds) for `Staked_Locked` pools |
| Position | `positionDetail.unlockTimeReached` | Boolean; whether `unlockTime` has passed (computed server-side). Use it directly — do not re-compute from current time. |
| Position | `positionDetail.nftId` | NFT-based LP position ID |
| Position | `positionDetail.active` | LP in range; `false` means current price is outside `tickLower..tickUpper` |
| Position | `positionDetail.positionIndex` | Redemption record ID; pass it as `--redemptionId` to `defi claim --claimType REDEMPTION` |

## How to read the response

| User question | Where to look |
|---|---|
| "What's my total DeFi value?" | `deFiTotalValue` |
| "Which protocols do I use?" | `deFiProtocolVOList[].protocolName` + `protocolTotalValue` |
| "What's my lending health factor?" | Protocol with `poolType=Lending` → `positionCollectionDetail.healthRate`. Health < 1.5 = high risk. |
| "Show me my LP positions" | Filter pools by `poolType="Liquidity Pool"`; `positionDetail.nftId` is the NFT ID. |
| "Are any of my LPs out of range?" | `positionDetail.active`; `false` means current price is outside `tickLower..tickUpper`. |
| "What can I claim?" | `tokenList.reward[]` shows unclaimed rewards / fees. |
| "What am I borrowing?" | `tokenList.borrow[]` (only for `Lending` positions). |
| "Is this protocol supported by Binance Wallet?" | Derived insights below. |
| "Any redemptions in progress?" | Derived insights below. |
| "Anything I can claim from redemptions?" | Derived insights below; suggest `defi claim --claimType REDEMPTION ...`. |

## Derived insights (compute at render time, not in the response)

| Concept | How to derive |
|---|---|
| Protocol supported by Binance Wallet | Reuse `defi protocol-list` results **already in the current conversation** — a position's `defiProtocolId` in those results → supported. **Do not auto-invoke `defi protocol-list` just to check this.** If the user has not run it this session and explicitly asks whether a protocol is supported, suggest they run `defi protocol-list` to get the supported set. |
| Redemption in progress | `poolType="Staked"` AND `assetType="locked"` AND `positionDetail.unlockTime` set AND `positionDetail.unlockTimeReached=false`. Show `unlockTime` so the user knows when funds will be claimable. |
| Claimable redemption | `poolType="Staked"` AND `assetType="locked"` AND `positionDetail.unlockTime` set AND `positionDetail.unlockTimeReached=true`. Tell the user they can call `defi claim --claimType REDEMPTION ...`. |

## Display rules (position-specific)

Show contract addresses next to token symbols, group by `protocolName`, warn on `healthRate < 1.5` without auto-acting, and don't convert raw ticks to a USD range unless asked — full wording with the numeric formatting rules in [defi.md](defi.md).

## Example (abbreviated)

```json
{
  "success": true,
  "data": {
    "deFiTotalValue": "1807.99",
    "deFiProtocolVOList": [
      {
        "binanceChainId": "56",
        "protocolId": "bsc_protocol_abc",
        "defiProtocolId": "protocol_abc",
        "protocolName": "Protocol ABC",
        "protocolTotalValue": "57.40",
        "healthRiskThresholds": "{...}",
        "poolList": [
          {
            "poolType": "Lending",
            "poolTemplateCode": "Lending_Hub_Spoke",
            "poolDetail": { "spokeName": "Main Market" },
            "positionCollectionList": [
              {
                "positionCollectionDetail": { "healthRate": "1.85" },
                "positionList": [
                  {
                    "underlyingAssetName": "USDT",
                    "tokenList": {
                      "supply": [
                        { "tokenSymbol": "USDT", "tokenAddress": "0x55d3...", "tokenAmount": "100", "tokenValue": "100.00" }
                      ]
                    }
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi.md` — gates, post-trade verification, display rules, and command summaries; open with `muse.read` at the start of any DeFi task.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-query-responses.md` — protocol/investment query parameters and responses; open with `muse.read` when parsing those responses.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-transactions.md` — transaction and preview parameters; open with `muse.read` before building a deposit, redeem, LP, claim, or preview call.
