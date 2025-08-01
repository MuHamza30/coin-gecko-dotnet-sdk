
# Data 3

## Structure

`Data3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActiveCryptocurrencies` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of active cryptocurrencies |
| `UpcomingIcos` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of upcoming icos |
| `OngoingIcos` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of ongoing icos |
| `EndedIcos` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of ended icos |
| `Markets` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of exchanges |
| `TotalMarketCap` | [`TotalMarketCap`](../../doc/models/total-market-cap.md) | Optional | cryptocurrencies total market cap |
| `TotalVolume` | [`TotalVolume2`](../../doc/models/total-volume-2.md) | Optional | cryptocurrencies total volume |
| `MarketCapPercentage` | [`MarketCapPercentage`](../../doc/models/market-cap-percentage.md) | Optional | cryptocurrencies market cap percentage |
| `MarketCapChangePercentage24hUsd` | [`double?`](../../doc/models/precision-enum.md) | Optional | cryptocurrencies market cap change percentage in 24 hours in usd |
| `UpdatedAt` | [`double?`](../../doc/models/precision-enum.md) | Optional | - |

## Example (as JSON)

```json
{
  "active_cryptocurrencies": 153.76,
  "upcoming_icos": 189.74,
  "ongoing_icos": 100.52,
  "ended_icos": 10.02,
  "markets": 128.96
}
```

