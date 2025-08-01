
# Custom Header Signature



Documentation for accessing and setting credentials for apiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| x-cg-demo-api-key | `string` | - | `XCgDemoApiKey` | `XCgDemoApiKey` |



**Note:** Auth credentials can be set using `ApiKeyAuthCredentials` in the client builder and accessed through `ApiKeyAuthCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using CoinGeckoPublicAPIV3.Standard;
using CoinGeckoPublicAPIV3.Standard.Authentication;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .ApiKeyAuthCredentials(
        new ApiKeyAuthModel.Builder(
            "x-cg-demo-api-key"
        )
        .Build())
    .Build();
```


