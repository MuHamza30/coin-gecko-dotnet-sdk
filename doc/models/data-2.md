
# Data 2

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MarketCap` | [`double?`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `MarketCapBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | category market cap in btc |
| `TotalVolume` | [`double?`](../../doc/models/precision-enum.md) | Optional | category total volume |
| `TotalVolumeBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | category total volume in btc |
| `MarketCapChangePercentage24h` | [`MarketCapChangePercentage24h`](../../doc/models/market-cap-change-percentage-24-h.md) | Optional | category market cap change percentage in 24 hours |
| `Sparkline` | `string` | Optional | category sparkline image url |

## Example (as JSON)

```json
{
  "market_cap": 185.84,
  "market_cap_btc": 23.48,
  "total_volume": 16.06,
  "total_volume_btc": 198.68,
  "market_cap_change_percentage_24h": {
    "btc": 91.94,
    "usd": 66.02
  }
}
```

