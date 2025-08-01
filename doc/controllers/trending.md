# Trending

```csharp
TrendingController trendingController = client.TrendingController;
```

## Class Name

`TrendingController`


# Trending-Search

This endpoint allows you **query trending search coins, NFTs and categories on CoinGecko in the last 24 hours**

```csharp
TrendingSearchAsync()
```

## Response Type

[`Task<Models.TrendingSearch>`](../../doc/models/trending-search.md)

## Example Usage

```csharp
try
{
    TrendingSearch result = await trendingController.TrendingSearchAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

