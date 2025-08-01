# Companies Beta

```csharp
CompaniesBetaController companiesBetaController = client.CompaniesBetaController;
```

## Class Name

`CompaniesBetaController`


# Companies-Public-Treasury

This endpoint allows you **query public companies’ Bitcoin or Ethereum holdings**

```csharp
CompaniesPublicTreasuryAsync(
    Models.CoinIdEnum coinId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `coinId` | [`CoinIdEnum`](../../doc/models/coin-id-enum.md) | Template, Required | coin ID |

## Response Type

[`Task<Models.CompaniesTreasury>`](../../doc/models/companies-treasury.md)

## Example Usage

```csharp
CoinIdEnum coinId = CoinIdEnum.Bitcoin;
try
{
    CompaniesTreasury result = await companiesBetaController.CompaniesPublicTreasuryAsync(coinId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

