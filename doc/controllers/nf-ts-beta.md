# NF Ts Beta

```csharp
NFTsBetaController nFTsBetaController = client.NFTsBetaController;
```

## Class Name

`NFTsBetaController`

## Methods

* [Nfts-List](../../doc/controllers/nf-ts-beta.md#nfts-list)
* [Nfts-Id](../../doc/controllers/nf-ts-beta.md#nfts-id)
* [Nfts-Contract-Address](../../doc/controllers/nf-ts-beta.md#nfts-contract-address)


# Nfts-List

This endpoint allows you to **query all supported NFTs with ID, contract address, name, asset platform ID and symbol on CoinGecko**

```csharp
NftsListAsync(
    Models.Order5Enum? order = null,
    int? perPage = null,
    int? page = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order5Enum?`](../../doc/models/order-5-enum.md) | Query, Optional | use this to sort the order of responses |
| `perPage` | `int?` | Query, Optional | total results per page <br> Valid values: 1...250 |
| `page` | `int?` | Query, Optional | page through results |

## Response Type

[`Task<Models.NFTList>`](../../doc/models/nft-list.md)

## Example Usage

```csharp
try
{
    NFTList result = await nFTsBetaController.NftsListAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Nfts-Id

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection ID**

```csharp
NftsIdAsync(
    string id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | NFTs ID <br> *refers to [`/nfts/list`](/reference/nfts-list). |

## Response Type

[`Task<Models.NFTData>`](../../doc/models/nft-data.md)

## Example Usage

```csharp
string id = "pudgy-penguins";
try
{
    NFTData result = await nFTsBetaController.NftsIdAsync(id);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Nfts-Contract-Address

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection contract address and respective asset platform**

```csharp
NftsContractAddressAsync(
    string assetPlatformId,
    string contractAddress)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `string` | Template, Required | the contract address of token |

## Response Type

[`Task<Models.NFTData>`](../../doc/models/nft-data.md)

## Example Usage

```csharp
string assetPlatformId = "ethereum";
string contractAddress = "0xBd3531dA5CF5857e7CfAA92426877b022e612cf8";
try
{
    NFTData result = await nFTsBetaController.NftsContractAddressAsync(
        assetPlatformId,
        contractAddress
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

