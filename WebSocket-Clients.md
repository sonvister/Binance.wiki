### WebSocket Clients
This library provides a complete implementation of the [Binance WebSocket API](https://www.binance.com/restapipub.html) in the following interfaces:

#### Depth Endpoint
Get real-time depth update events using [`IDepthWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IDepthWebSocketClient.cs).
```c#
var client = serviceProvider.GetService<IDepthWebSocketClient>();

client.DepthUpdate += OnDepthUpdateEvent; // optional event subscribing.
    
var task = Task.Run(() => client.SubscribeAsync(Symbol.BTC_USDT, evt =>
{
    // optional inline event handler.
}, cts.Token));

// ...

cts.Cancel();
await task;
```
```c#
void OnDepthUpdateEvent(object sender, DepthUpdateEventArgs evt)
{
    // ...
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var client = serviceProvider.GetService<IDepthWebSocketClient>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => client.SubscribeAsync(Symbol.BTC_USDT,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

#### Candlestick Endpoint
Get real-time candlestick events using [`ICandlestickWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ICandlestickWebSocketClient.cs).
```c#
var client = serviceProvider.GetService<ICandlestickWebSocketClient>();

client.Candlestick += OnCandlestickEvent; // optional event subscribing.

var task = Task.Run(() => client.SubscribeAsync(Symbol.BTC_USDT, CandlestickInterval.Hour, evt =>
{
    // optional inline event handler.
}, cts.Token));

// ...

cts.Cancel();
await task;
```
```c#
void OnCandlestickEvent(object sender, CandlestickEventArgs evt)
{
    // ...
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var client = serviceProvider.GetService<ICandlestickWebSocketClient>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => client.SubscribeAsync(Symbol.BTC_USDT, CandlestickInterval.Hour,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

#### Trades Endpoint
Get real-time aggregate trade events using [`ITradesWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ITradesWebSocketClient.cs).
```c#
var client = serviceProvider.GetService<ITradesWebSocketClient>();

client.AggregateTrade += OnAggregateTradeEvent; // optional event subscribing.

var task = Task.Run(() => client.SubscribeAsync(Symbol.BTC_USDT, evt => 
{
    // optional inline event handler.
}, cts.Token));

// ...

cts.Cancel();
await task;
}
```
```c#
void OnAggregateTradeEvent(object sender, AggregateTradeEventArgs evt)
{
    // ...
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var client = serviceProvider.GetService<ITradesWebSocketClient>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => client.SubscribeAsync(Symbol.BTC_USDT,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```

#### User Data Endpoint
Get real-time account update events using [`IUserDataWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IUserDataWebSocketClient.cs).
```c#
var client = serviceProvider.GetService<IUserDataWebSocketClient>();

// optional (preferred) event subscribing.
client.AccountUpdate += OnAccountUpdateEvent;
client.OrderUpdate += OnOrderUpdateEvent;
client.TradeUpdate += OnTradeUpdateEvent;

var task = Task.Run(() => client.SubscribeAsync(user, evt => 
{
    // optional inline event handler (where 'evt' is the base UserDataEventArgs type).
}, cts.Token));

// ...

cts.Cancel();
await task;
```
```c#
void OnAccountUpdateEvent(object sender, AccountUpdateEventArgs evt)
{
    // ...
}
void OnOrderUpdateEvent(object sender, OrderUpdateEventArgs evt)
{
    // ...
}
void OnTradeUpdateEvent(object sender, TradeUpdateEventArgs evt)
{
    // ...
}
```
Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.
```c#
var client = serviceProvider.GetService<IUserDataWebSocketClient>();

using (var controller = new TaskController())
{
    controller.Begin(tkn => client.SubscribeAsync(user,
        evt => { /* optional inline event handler. */ }, tkn),
        err => { /* optional inline exception handler. */ });

    // ...

    // NOTE: The encapsulated Task is canceled and awaited when the controller is disposed.
}
```
