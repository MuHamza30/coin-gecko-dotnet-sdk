# Ping

```csharp
PingController pingController = client.PingController;
```

## Class Name

`PingController`


# Ping-Server

This endpoint allows you to **check the API server status**

```csharp
PingServerAsync()
```

## Response Type

[`Task<Models.Ping>`](../../doc/models/ping.md)

## Example Usage

```csharp
try
{
    Ping result = await pingController.PingServerAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

