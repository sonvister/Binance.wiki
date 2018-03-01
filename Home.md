# Binance Wiki ![](https://github.com/sonvister/Binance/blob/master/images/logo.png?raw=true)
A full-featured .NET **[Binance API](https://github.com/binance-exchange/binance-official-api-docs)** designed for ease of use.

Compatible with **.NET Standard 2.0** and **.NET Framework 4.7.1**.

[![](https://img.shields.io/github/last-commit/sonvister/Binance.svg)](https://github.com/sonvister/Binance)

This library provides a complete .NET facade (*or wrapper*) of the official [Binance API](https://github.com/binance-exchange/binance-official-api-docs).

## IBinanceApi
The [`IBinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceApi.cs) interface is an abstraction of the Binance REST API whose methods return immutable domain/value objects and HTTP error responses as exceptions.

The library is designed to be used with dependency injection using  ServiceCollection and ServiceProvider classes, but services can also be instantiated directly with their default dependencies and no logging capabilities.

For example, instantiating the Binance API:
```c#
var api = serviceProvider.GetService<IBinanceApi>();

  // or...

var api = new BinanceApi();
```

*NOTE*: The [`BinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/BinanceApi.cs) class does not require an API-Key or API-Secret for instantiation unlike most other API implementations. Instead, [Authentication](https://github.com/sonvister/Binance/wiki/Authentication) information is only required where necessary and passed via method injection with an [`IBinanceApiUser`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/User/IBinanceApiUser.cs) instance.

### IBinanceHttpClient

An alternative to the high-level REST API interface `IBinanceApi`, is the lower-level [`IBinanceHttpClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceHttpClient.cs) interface with all the same capabilities but with methods that return string values as either JSON objects or arrays as received from Binance. The implementation is a singleton and can be accessed multiple ways:

```c#
var httpClient = serviceProvider.GetService<IBinanceHttpClient>();

  // or...

var httpClient = BinanceHttpClient.Instance;

  // or...

var httpClient = api.HttpClient; // ...property on IBinanceApi.
```

## General Information
All REST API methods are asynchronous with an optional `CancellationToken` 'token' parameter.

For consistency with the Binance REST API:
- All `IEnumerable<>` data is returned in **ascending** chronological order (*oldest first, newest last*).

### Timestamps
All `DateTime` properties are UTC.

Timestamps from [Binance API](https://github.com/binance-exchange/binance-official-api-docs) are converted from Unix time milliseconds using:
```C#
DateTimeOffset.FromUnixTimeMilliseconds(timestamp).UtcDateTime;
```
*NOTE*: If you want to convert **UTC** `DateTime` to a timestamp (Unix time milliseconds), use the `ToTimestamp()` extension.

## Rate Limiting
The [`IBinanceHttpClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceHttpClient.cs) implementation has an [`IApiRateLimiter`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/RateLimit/IApiRateLimiter.cs) that ensures the API request rate doesn't exceed a configurable threshold. This helps provide *fair* use of the Binance API and to prevent *potentially* being IP banned.

### *Default* Request Rate Limits
  - Count: 1200
  - Duration: 1 minute
  - Burst Count: 100
  - Burst Duration: 1 second

### *Default* Order Rate Limits
  - Count: 100000
  - Duration: 1 day
  - Burst Count: 10
  - Burst Duration: 1 minute

*NOTE*: Currently, only the `Place`, `Get`, and `Cancel` order methods use the 'order' rate limiter associated with the User; all other methods use the 'request' rate limiter associated with the API.

## Configuration Options
The following class is used to provide configurable default options: [`BinanceApiOptions`](https://github.com/sonvister/Binance/blob/master/src/Binance/Options/BinanceApiOptions.cs). The `BinanceConsoleApp` demonstrates how these options can be configured using an external JSON file.
