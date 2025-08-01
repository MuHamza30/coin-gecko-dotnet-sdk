# Search

```csharp
SearchController searchController = client.SearchController;
```

## Class Name

`SearchController`


# Search-Data

This endpoint allows you to **search for coins, categories and markets listed on CoinGecko**

```csharp
SearchDataAsync(
    string query)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | search query |

## Response Type

[`Task<Models.Search>`](../../doc/models/search.md)

## Example Usage

```csharp
string query = "query0";
try
{
    Search result = await searchController.SearchDataAsync(query);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

