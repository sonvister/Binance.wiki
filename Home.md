# Binance Wiki ![](https://github.com/sonvister/Binance/blob/master/images/logo.png?raw=true)
A full-featured .NET Standard 2.0 **[Binance API](https://www.binance.com/restapipub.html)** facade designed for ease of use.

[![](https://img.shields.io/github/last-commit/sonvister/Binance.svg)](https://github.com/sonvister/Binance)

This library provides a complete implementation of the [Binance REST API](https://www.binance.com/restapipub.html) in the [`IBinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceApi.cs) interface (a high-level facade which provides a simple abstraction to interact with the remote Binance REST API returning immutable domain objects and HTTP response status through the use of exceptions).

*NOTE*: The [`IBinanceApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/IBinanceApi.cs) interface is `IDisposable` and does not require an API Key or Secret for instantiation. [Authentication](#authentication) information is only required where necessary.
```c#
var api = serviceProvider.GetService<IBinanceApi>();

// or...

var api = new BinanceApi();
```
Alternatively, the low-level [`IBinanceJsonApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/Json/IBinanceJsonApi.cs) interface can be used with all the same capabilities, but returns JSON instead.
```c#
var jsonApi = serviceProvider.GetService<IBinanceJsonApi>();

// or...

var jsonApi = api.JsonApi; // ...property of IBinanceApi.
```
All API methods are asynchronous with an optional `CancellationToken` parameter.

### General Information
For consistency with the Binance REST API:
- All timestamp related fields are in milliseconds (Unix time).
- All `IEnumerable<>` data is returned in **ascending** chronological order (oldest first, newest last).

### Rate Limiting
Built into the [`IBinanceJsonApi`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/Json/IBinanceJsonApi.cs) implementation is an [`IRateLimiter`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/RateLimit/IRateLimiter.cs) that ensures the API call rate doesn't exceed a configurable threshold. This helps provide *fair* use of the Binance API and to prevent *potentially* being disconnected or blocked.

#### *Default* Query Rate Limits
  - Count: 1200
  - Duration: 1 minute
  - Burst Count: 100
  - Burst Duration: 1 second

#### *Default* Order Rate Limits
  - Count: 100000
  - Duration: 1 day
  - Burst Count: 10
  - Burst Duration: 1 minute

*NOTE*: Currently, only the `Place`, `Get`, and `Cancel` order methods use the 'order' rate limiter associated with the User; all other methods use the 'query' rate limiter associated with the API.

### Configuration Options
The following classes are used to provide configurable options: [`BinanceJsonApiOptions`](https://github.com/sonvister/Binance/blob/master/src/Binance/Options/BinanceJsonApiOptions.cs) and [`UserDataWebSocketClientOptions`](https://github.com/sonvister/Binance/blob/master/src/Binance/Options/UserDataWebSocketClientOptions.cs). The `BinanceConsoleApp` demonstrates how these options can be configured using a JSON file.
