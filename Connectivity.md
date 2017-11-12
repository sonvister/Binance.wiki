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

#### Server Time
```c#
var time = await api.GetTimeAsync(); // UTC date/time.
var timestamp = await api.GetTimestampAsync(); // Unix time milliseconds.
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTime.cs).