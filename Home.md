# Binance Wiki ![](https://github.com/sonvister/Binance/blob/master/images/logo.png?raw=true)
A full-featured .NET **[Binance API](https://github.com/binance-exchange/binance-official-api-docs)** facade designed for ease of use.

Compatible with **.NET Standard 2.0** and **.NET Framework 4.7.1**.

[![](https://img.shields.io/github/last-commit/sonvister/Binance.svg)](https://github.com/sonvister/Binance)

This library provides a complete implementation of the [Binance REST API](https://github.com/binance-exchange/binance-official-api-docs) in the [`IBinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceApi.cs) interface (a high-level facade which provides a simple abstraction to interact with the remote Binance REST API returning immutable domain/value objects and HTTP response status through the use of exceptions).

The library is intented to be used with dependency injection using  ServiceCollection and ServiceProvider classes, but services can also be instantiated directly with default dependencies and no logging capabilities.
```c#
var api = serviceProvider.GetService<IBinanceApi>();

  // or...

var api = new BinanceApi();
```
*NOTE*: The [`BinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/BinanceApi.cs) class does not require an API Key or Secret for instantiation unlike most other API implementations. Instead, [Authentication](https://github.com/sonvister/Binance/wiki/Authentication) information is only required when necessary via method injection and the [`IBinanceApiUser`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/User/IBinanceApiUser.cs) interface.

An alternative to the high-level interface `IBinanceApi`, is the low-level [`IBinanceHttpClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceHttpClient.cs) interface with all the same capabilities but returns string values as either JSON objects or arrays as received from Binance.

```c#
var client = serviceProvider.GetService<IBinanceHttpClient>(); // singleton.

  // or...

var client = BinanceHttpClient.Instance; // singleton.

  // or...

var client = api.HttpClient; // ...property on IBinanceApi.
```
All API methods are asynchronous with an optional `CancellationToken` parameter.

### General Information
For consistency with the Binance REST API:
- All `IEnumerable<>` data is returned in **ascending** chronological order (oldest first, newest last).

#### Timestamps
All `DateTime` properties are UTC.

Timestamps from [Binance API](https://github.com/binance-exchange/binance-official-api-docs) are converted from Unix time milliseconds using:
```C#
DateTimeOffset.FromUnixTimeMilliseconds(timestamp).UtcDateTime;
```
*NOTE*: If you want to convert **UTC** `DateTime` to a timestamp (Unix time milliseconds), use the `ToTimestamp()` extension.

### Rate Limiting
Built into the [`IBinanceHttpClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceHttpClient.cs) implementation is an [`IApiRateLimiter`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/RateLimit/IApiRateLimiter.cs) that ensures the API call rate doesn't exceed a configurable threshold. This helps provide *fair* use of the Binance API and to prevent *potentially* being IP banned.

#### *Default* Request Rate Limits
  - Count: 1200
  - Duration: 1 minute
  - Burst Count: 100
  - Burst Duration: 1 second

#### *Default* Order Rate Limits
  - Count: 100000
  - Duration: 1 day
  - Burst Count: 10
  - Burst Duration: 1 minute

*NOTE*: Currently, only the `Place`, `Get`, and `Cancel` order methods use the 'order' rate limiter associated with the User; all other methods use the 'request' rate limiter associated with the API.

### Configuration Options
The following classes are used to provide configurable options: [`BinanceApiOptions`](https://github.com/sonvister/Binance/blob/master/src/Binance/Options/BinanceApiOptions.cs) and [`UserDataWebSocketClientOptions`](https://github.com/sonvister/Binance/blob/master/src/Binance/Options/UserDataWebSocketClientOptions.cs). The `BinanceConsoleApp` demonstrates how these options can be configured using a JSON file.
