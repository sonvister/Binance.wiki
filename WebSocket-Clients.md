### WebSocket Clients
This library provides a complete implementation of the [Binance WebSocket API](https://www.binance.com/restapipub.html) in the following interfaces:

*NOTE*: Examples have been removed, but will be replaced soon...

#### Depth Endpoint
Get real-time depth update events using [`IDepthWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IDepthWebSocketClient.cs).

```C#
// TODO
```

```C#
void OnDepthUpdateEvent(object sender, DepthUpdateEventArgs evt)
{
    // ...
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.

```C#
// TODO
```

#### Candlestick Endpoint
Get real-time candlestick events using [`ICandlestickWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ICandlestickWebSocketClient.cs).

```C#
```

```C#
void OnCandlestickEvent(object sender, CandlestickEventArgs evt)
{
    // ...
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.

```C#
// TODO
```

#### Trades Endpoint
Get real-time aggregate trade events using [`ITradesWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/ITradesWebSocketClient.cs).

```C#
// TODO
```

```C#
void OnAggregateTradeEvent(object sender, AggregateTradeEventArgs evt)
{
    // ...
}
```

Optionally, you can use the `IDisposable` [`TaskController`](https://github.com/sonvister/Binance/blob/master/src/Binance/Utility/TaskController.cs) to encapsulate the `Task` and `CancellationTokenSource`.

```C#
// TODO
```

#### User Data Endpoint
Get real-time account update events using [`IUserDataWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/Api/WebSocket/IUserDataWebSocketClient.cs).

```C#
// TODO
```

```C#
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

```C#
// TODO
```
