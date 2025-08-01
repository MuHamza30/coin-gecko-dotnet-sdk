
# Exchanges

## Structure

`Exchanges`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | exchange ID |
| `Name` | `string` | Optional | exchange name |
| `YearEstablished` | [`double?`](../../doc/models/precision-enum.md) | Optional | exchange established year |
| `Country` | `string` | Optional | exchange country |
| `Description` | `string` | Optional | exchange description |
| `Url` | `string` | Optional | exchange website url |
| `Image` | `string` | Optional | exchange image url |
| `HasTradingIncentive` | `bool?` | Optional | exchange trading incentive |
| `TrustScore` | [`double?`](../../doc/models/precision-enum.md) | Optional | exchange trust score |
| `TrustScoreRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | exchange trust score rank |
| `TradeVolume24hBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | exchange trade volume in BTC in 24 hours |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "year_established": 14.02,
  "country": "country0",
  "description": "description4"
}
```

