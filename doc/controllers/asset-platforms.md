# Asset Platforms

```csharp
AssetPlatformsController assetPlatformsController = client.AssetPlatformsController;
```

## Class Name

`AssetPlatformsController`

## Methods

* [Asset-Platforms-List](../../doc/controllers/asset-platforms.md#asset-platforms-list)
* [Token-Lists](../../doc/controllers/asset-platforms.md#token-lists)


# Asset-Platforms-List

This endpoint allows you to **query all the asset platforms on CoinGecko**

```csharp
AssetPlatformsListAsync(
    Models.FilterEnum? filter = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterEnum?`](../../doc/models/filter-enum.md) | Query, Optional | apply relevant filters to results |

## Response Type

[`Task<List<Models.AssetPlatform>>`](../../doc/models/asset-platform.md)

## Example Usage

```csharp
try
{
    List<AssetPlatform> result = await assetPlatformsController.AssetPlatformsListAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
[
  {
    "id": "polygon-pos",
    "chain_identifier": 137,
    "name": "Polygon POS",
    "shortname": "MATIC",
    "native_coin_id": "matic-network",
    "image": {
      "thumb": "https://coin-images.coingecko.com/asset_platforms/images/15/thumb/polygon_pos.png?1706606645",
      "small": "https://coin-images.coingecko.com/asset_platforms/images/15/small/polygon_pos.png?1706606645",
      "large": "https://coin-images.coingecko.com/asset_platforms/images/15/large/polygon_pos.png?1706606645"
    }
  }
]
```


# Token-Lists

This endpoint allows you to **get full list of tokens of a blockchain network (asset platform) that is supported by [Ethereum token list standard](https://tokenlists.org/)**

```csharp
TokenListsAsync(
    string assetPlatformId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |

## Response Type

[`Task<Models.TokenLists>`](../../doc/models/token-lists.md)

## Example Usage

```csharp
string assetPlatformId = "ethereum";
try
{
    TokenLists result = await assetPlatformsController.TokenListsAsync(assetPlatformId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

