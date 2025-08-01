
# Coins Historical Data

## Structure

`CoinsHistoricalData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | coin ID |
| `Symbol` | `string` | Optional | coin symbol |
| `Name` | `string` | Optional | coin name |
| `Localization` | `Dictionary<string, string>` | Optional | coin localization |
| `Image` | [`Image1`](../../doc/models/image-1.md) | Optional | coin image url |
| `MarketData` | [`MarketData1`](../../doc/models/market-data-1.md) | Optional | coin market data |
| `CommunityData` | [`CommunityData1`](../../doc/models/community-data-1.md) | Optional | coin community data |
| `DeveloperData` | [`DeveloperData1`](../../doc/models/developer-data-1.md) | Optional | coin developer data |
| `PublicInterestStats` | [`PublicInterestStats`](../../doc/models/public-interest-stats.md) | Optional | coin public interest stats |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "localization": {
    "key0": "localization6",
    "key1": "localization7",
    "key2": "localization8"
  },
  "image": {
    "thumb": "thumb4",
    "small": "small0"
  }
}
```

