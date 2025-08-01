
# Ticker 1

## Structure

`Ticker1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | `string` | Optional | coin ticker base currency |
| `Target` | `string` | Optional | coin ticker target currency |
| `Market` | [`Market1`](../../doc/models/market-1.md) | Optional | coin ticker exchange |
| `Last` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker last price |
| `Volume` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker volume |
| `CostToMoveUpUsd` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move up in usd |
| `CostToMoveDownUsd` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move down in usd |
| `ConvertedLast` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price |
| `ConvertedVolume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume |
| `TrustScore` | `string` | Optional | coin ticker trust score |
| `BidAskSpreadPercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage |
| `Timestamp` | `string` | Optional | coin ticker timestamp |
| `LastTradedAt` | `string` | Optional | coin ticker last traded timestamp |
| `LastFetchAt` | `string` | Optional | coin ticker last fetch timestamp |
| `IsAnomaly` | `bool?` | Optional | coin ticker anomaly |
| `IsStale` | `bool?` | Optional | coin ticker stale |
| `TradeUrl` | `string` | Optional | coin ticker trade url |
| `TokenInfoUrl` | `string` | Optional | coin ticker token info url |
| `CoinId` | `string` | Optional | coin ticker base currency coin ID |
| `TargetCoinId` | `string` | Optional | coin ticker target currency coin ID |

## Example (as JSON)

```json
{
  "base": "base6",
  "target": "target2",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false,
    "logo": "logo6"
  },
  "last": 196.0,
  "volume": 195.86
}
```

