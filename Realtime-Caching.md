#### Realtime Caching
The in-memory cache classes are high-level implementations that utilize the corresponding Web Socket client to provide a local copy of the order book, trade history, price chart, etc. for a symbol that is also updated in real-time. Applications are notified of updates via an event handler, callback, or both.

*NOTE*: Multiple event listener classes can be linked to the `...Cache` implementations though the `Update` event.

*NOTE*: Examples have been removed, but will be replaced soon...

##### Order Book Cache
Use an [`IOrderBookCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IOrderBookCache.cs) (with an [`IDepthWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IDepthWebSocketClient.cs)) to create a real-time, synchronized order book for a symbol. Refer to the BinanceMarketDepth sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceMarketDepth/Program.cs).

```C#
// TODO
```

```C#
void OnUpdateEvent(object sender, OrderBookCacheEventArgs evt)
{
    // Event has an immutable copy of the order book.
    var price = evt.OrderBook.Top.Bid.Price;
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.

```C#
// TODO
```

##### Aggregate Trades Cache
Use an [`IAggregateTradesCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IAggregateTradesCache.cs) (with an [`ITradesWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ITradesWebSocketClient.cs)) to create a real-time, synchronized trade history for a symbol. Refer to the BinanceTradeHistory sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceTradeHistory/Program.cs).

```C#
// TODO
```

```C#
void OnUpdateEvent(object sender, AggregateTradesCacheEventArgs evt)
{
    // Event has an immutable copy of aggregate trades.
    var trades = evt.Trades.
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```C#
// TODO
```

##### Candlesticks Cache
Use an [`ICandlesticksCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/ICandlesticksCache.cs) (with an [`ICandlestickWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ICandlestickWebSocketClient.cs)) to create a real-time, synchronized price chart for a symbol. Refer to the BinancePriceChart sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinancePriceChart/Program.cs).

```C#
// TODO
```

```C#
void OnUpdateEvent(object sender, CandlesticksCacheEventArgs evt)
{
    // Event has an immutable copy of candlesticks.
    var candlesticks = evt.Candlesticks.
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.

```C#
// TODO
```

##### Account Info Cache
Use an [`IAccountInfoCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IAccountInfoCache.cs) (with an [`IUserDataWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IUserDataWebSocketClient.cs)) to create a real-time, synchronized account profile for a user. Refer to the following for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Examples/AccountBalancesExample.cs).

```C#
// TODO
```

```C#
void OnUpdateEvent(object sender, AccountInfoCacheEventArgs evt)
{
    // Event has an immutable copy of account info.
    var accountInfo = evt.AccountInfo.
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```C#
// TODO
```
