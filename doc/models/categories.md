
# Categories

## Structure

`Categories`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | category ID |
| `Name` | `string` | Optional | category name |
| `MarketCap` | [`double?`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `MarketCapChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | category market cap change in 24 hours |
| `Content` | `string` | Optional | category description |
| `Top3CoinsId` | `List<string>` | Optional | IDs of top 3 coins in the category |
| `Top3Coins` | `List<string>` | Optional | images of top 3 coins in the category |
| `Volume24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | category volume in 24 hours |
| `UpdatedAt` | `string` | Optional | category last updated time |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "market_cap": 30.16,
  "market_cap_change_24h": 159.28,
  "content": "content8"
}
```

