#### Realtime Caching
The caching classes are high-level implementations that utilize the corresponding WebSocket client to provide a local copy of the order book, trade history, price chart, etc. for a symbol that is also updated in real-time. Applications are notified of updates via an event handler, callback, or both.

*NOTE*: Multiple event listener classes can be linked to the `...Cache` implementations though the `Update` event.

##### Order Book Cache
Use an [`IOrderBookCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IOrderBookCache.cs) (with an [`IDepthWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IDepthWebSocketClient.cs)) to create a real-time, synchronized order book for a symbol. Refer to the BinanceMarketDepth sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceMarketDepth/Program.cs).
```c#
var cache = serviceProvider.GetService<IOrderBookCache>();

cache.Update += OnUpdateEvent; // optionally, subscribe to update events.

var task = Task.Run(() => cache.SubscribeAsync(Symbol.BTC_USDT, evt =>
{
    // optionally, use an inline event handler.
}, cts.Token)); // starts synchronization.

// ...

var price = cache.OrderBook.Top.Bid.Price; // access latest order book (thread-safe).
var book = cache.OrderBook; // keep a static (snapshot) reference of order book.

// ...

cts.Cancel(); // end the task.
await task; // wait for task to complete.
```
```c#
void OnUpdateEvent(object sender, OrderBookCacheEventArgs evt)
{
    // Event has an immutable copy of the order book.
    var price = evt.OrderBook.Top.Bid.Price;
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var cache = serviceProvider.GetService<IOrderBookCache>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => cache.SubscribeAsync(Symbol.BTC_USDT,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

##### Aggregate Trades Cache
Use an [`IAggregateTradesCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IAggregateTradesCache.cs) (with an [`ITradesWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ITradesWebSocketClient.cs)) to create a real-time, synchronized trade history for a symbol. Refer to the BinanceTradeHistory sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceTradeHistory/Program.cs).
```c#
var cache = serviceProvider.GetService<IAggregateTradeCache>();

cache.Update += OnUpdateEvent; // optionally, subscribe to update events.

var task = Task.Run(() => cache.SubscribeAsync(Symbol.BTC_USDT, evt =>
{
    // optionally, use an inline event handler.
}, cts.Token)); // starts synchronization.

// ...

var trades = cache.Trades; // access latest aggregate trades (thread-safe).

// ...

cts.Cancel(); // end the task.
await task; // wait for task to complete.
```
```c#
void OnUpdateEvent(object sender, AggregateTradesCacheEventArgs evt)
{
    // Event has an immutable copy of aggregate trades.
    var trades = evt.Trades.
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var cache = serviceProvider.GetService<IAggregateTradeCache>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => cache.SubscribeAsync(Symbol.BTC_USDT,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

##### Candlesticks Cache
Use an [`ICandlesticksCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/ICandlesticksCache.cs) (with an [`ICandlestickWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ICandlestickWebSocketClient.cs)) to create a real-time, synchronized price chart for a symbol. Refer to the BinancePriceChart sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinancePriceChart/Program.cs).

```c#
var cache = serviceProvider.GetService<ICandlesticksCache>();

cache.Update += OnUpdateEvent; // optionally, subscribe to update events.

var task = Task.Run(() => cache.SubscribeAsync(Symbol.BTC_USDT, CandlestickInterval.Hour, evt =>
{
    // optionally, use an inline event handler.
}, cts.Token)); // starts synchronization.

// ...

var candlesticks = cache.Candlestics; // access latest candlesticks (thread-safe).

// ...

cts.Cancel(); // end the task.
await task; // wait for task to complete.
```
```c#
void OnUpdateEvent(object sender, CandlesticksCacheEventArgs evt)
{
    // Event has an immutable copy of candlesticks.
    var candlesticks = evt.Candlesticks.
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var cache = serviceProvider.GetService<ICandlesticksCache>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => cache.SubscribeAsync(Symbol.BTC_USDT, CandlestickInterval.Hour,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

##### Account Info Cache
Use an [`IAccountInfoCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IAccountInfoCache.cs) (with an [`IUserDataWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IUserDataWebSocketClient.cs)) to create a real-time, synchronized account profile for a user. Refer to the following for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Examples/AccountBalancesExample.cs).

```c#
var cache = serviceProvider.GetService<IAccountInfoCache>();

cache.Update += OnUpdateEvent; // optionally, subscribe to update events.

var task = Task.Run(() => cache.SubscribeAsync(user, evt =>
{
    // optionally, use an inline event handler.
}, cts.Token)); // starts synchronization.

// ...

var accountInfo = cache.AccountInfo; // access latest candlesticks (thread-safe).

// ...

cts.Cancel(); // end the task.
await task; // wait for task to complete.
```
```c#
void OnUpdateEvent(object sender, AccountInfoCacheEventArgs evt)
{
    // Event has an immutable copy of account info.
    var accountInfo = evt.AccountInfo.
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var cache = serviceProvider.GetService<IAccountInfoCache>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => cache.SubscribeAsync(user,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```
