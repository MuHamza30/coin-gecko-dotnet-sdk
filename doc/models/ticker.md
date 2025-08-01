
# Ticker

## Structure

`Ticker`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | `string` | Optional | coin ticker base currency |
| `Target` | `string` | Optional | coin ticker target currency |
| `Market` | [`Market`](../../doc/models/market.md) | Optional | coin ticker exchange |
| `Last` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker last price |
| `Volume` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker volume |
| `ConvertedLast` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price |
| `ConvertedVolume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume |
| `TrustScore` | `string` | Optional | coin ticker trust score |
| `BidAskSpreadPercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage |
| `Timestamp` | `DateTime?` | Optional | coin ticker timestamp |
| `LastTradedAt` | `DateTime?` | Optional | coin ticker last traded timestamp |
| `LastFetchAt` | `DateTime?` | Optional | coin ticker last fetch timestamp |
| `IsAnomaly` | `bool?` | Optional | coin ticker anomaly |
| `IsStale` | `bool?` | Optional | coin ticker stale |
| `TradeUrl` | `string` | Optional | coin ticker trade url |
| `TokenInfoUrl` | `string` | Optional | coin ticker token info url |
| `CoinId` | `string` | Optional | coin ticker base currency coin ID |
| `TargetCoinId` | `string` | Optional | coin ticker target currency coin ID |

## Example (as JSON)

```json
{
  "base": "base8",
  "target": "target0",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false
  },
  "last": 234.22,
  "volume": 114.08
}
```

