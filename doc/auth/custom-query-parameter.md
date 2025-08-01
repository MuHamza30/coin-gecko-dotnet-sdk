
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKeyQueryParam.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| x_cg_demo_api_key | `string` | - | `XCgDemoApiKey` | `XCgDemoApiKey` |



**Note:** Auth credentials can be set using `ApiKeyQueryParamCredentials` in the client builder and accessed through `ApiKeyQueryParamCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using CoinGeckoPublicAPIV3.Standard;
using CoinGeckoPublicAPIV3.Standard.Authentication;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .ApiKeyQueryParamCredentials(
        new ApiKeyQueryParamModel.Builder(
            "x_cg_demo_api_key"
        )
        .Build())
    .Build();
```


