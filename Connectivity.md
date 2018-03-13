### Connectivity
##### *Minimal* Examples
- [Minimal](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Examples/MinimalWithDependencyInjection.cs) with dependency injection (*recommended*).
- [Minimal](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Examples/MinimalWithoutDependencyInjection.cs) without dependency injection.

*NOTE*: C# 7.1 is required for `async Main()` (*set language version in project advanced build properties*).

#### Ping
```c#
var successful = await api.PingAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Ping.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#test-connectivity)

#### Server Time
```c#
var time = await api.GetTimeAsync(); // UTC date/time.
var timestamp = await api.GetTimestampAsync(); // Unix time milliseconds.
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTime.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#check-server-time)

#### System (Binance Exchange) Status
Get system status.
```C#
var status = await api.GetSystemStatusAsync();
```

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetStatus.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#system-status-system)

#### Exchange Info
Get rate limit information.
```C#
var rateLimitInfo = await api.GetRateLimitInfoAsync();
```

*NOTE*: The remaining exchange information is incorporated into the static `Asset` and `Symbol` definitions, which can be updated with `Symbol.UpdateCacheAsync(api)`.

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#exchange-information)
