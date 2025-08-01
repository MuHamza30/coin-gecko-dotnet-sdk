# Categories

```csharp
CategoriesController categoriesController = client.CategoriesController;
```

## Class Name

`CategoriesController`

## Methods

* [Coins-Categories-List](../../doc/controllers/categories.md#coins-categories-list)
* [Coins-Categories](../../doc/controllers/categories.md#coins-categories)


# Coins-Categories-List

This endpoint allows you to **query all the coins categories on CoinGecko**

```csharp
CoinsCategoriesListAsync()
```

## Response Type

[`Task<Models.CategoriesList>`](../../doc/models/categories-list.md)

## Example Usage

```csharp
try
{
    CategoriesList result = await categoriesController.CoinsCategoriesListAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Categories

This endpoint allows you to **query all the coins categories with market data (market cap, volume, ...) on CoinGecko**

```csharp
CoinsCategoriesAsync(
    Models.Order2Enum? order = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order2Enum?`](../../doc/models/order-2-enum.md) | Query, Optional | sort results by field, default: market_cap_desc |

## Response Type

[`Task<Models.Categories>`](../../doc/models/categories.md)

## Example Usage

```csharp
try
{
    Categories result = await categoriesController.CoinsCategoriesAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

