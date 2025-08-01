# Global

```csharp
GlobalController globalController = client.GlobalController;
```

## Class Name

`GlobalController`

## Methods

* [Crypto-Global](../../doc/controllers/global.md#crypto-global)
* [Global-De Fi](../../doc/controllers/global.md#global-de-fi)


# Crypto-Global

This endpoint allows you **query cryptocurrency global data including active cryptocurrencies, markets, total crypto market cap and etc**

```csharp
CryptoGlobalAsync()
```

## Response Type

[`Task<Models.Global>`](../../doc/models/global.md)

## Example Usage

```csharp
try
{
    Global result = await globalController.CryptoGlobalAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Global-De Fi

This endpoint allows you **query top 100 cryptocurrency global decentralized finance (DeFi) data including DeFi market cap, trading volume**

```csharp
GlobalDeFiAsync()
```

## Response Type

[`Task<Models.GlobalDeFi>`](../../doc/models/global-de-fi.md)

## Example Usage

```csharp
try
{
    GlobalDeFi result = await globalController.GlobalDeFiAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

