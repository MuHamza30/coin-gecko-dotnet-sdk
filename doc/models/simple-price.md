
# Simple Price

## Structure

`SimplePrice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Usd` | [`double?`](../../doc/models/precision-enum.md) | Optional | price in USD |
| `UsdMarketCap` | [`double?`](../../doc/models/precision-enum.md) | Optional | market cap in USD |
| `Usd24hVol` | [`double?`](../../doc/models/precision-enum.md) | Optional | 24hr volume in USD |
| `Usd24hChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | 24hr change in USD |
| `LastUpdatedAt` | [`double?`](../../doc/models/precision-enum.md) | Optional | last updated timestamp |

## Example (as JSON)

```json
{
  "bitcoin": {
    "usd": 67187.3358936566,
    "usd_market_cap": 1317802988326.25,
    "usd_24h_vol": 31260929299.5248,
    "usd_24h_change": 3.63727894677354,
    "last_updated_at": 1711356300
  },
  "usd": 122.3,
  "usd_market_cap": 46.44,
  "usd_24h_vol": 93.64,
  "usd_24h_change": 36.04,
  "last_updated_at": 213.38
}
```

