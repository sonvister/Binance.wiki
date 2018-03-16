## General Information
The in-memory cache classes are high-level implementations that utilize the respective WebSocket client to provide a local copy of the order book, trade history, price chart, etc. for a symbol that is also updated in real-time. Applications are notified of updates via an event handler, callback, or both.

*NOTE*: Multiple event listener handlers can be linked to the `...Cache` implementations though the `Update` event.

### Dependency Injection

As shown, each of the web socket caches can be instantiated using the dependency injection `ServiceProvider`.
```C#
var cache = serviceProvider.GetService<IAggregateTradeWebSocketCache>();
```
For simplicity, the following examples use the default constructors to instantiate services.

### Automatic Streaming
The web socket caches use the web socket clients which include automatic stream control triggered by calls to subscribe/unsubscribe. Streaming begins with subscribe and ends with unsubscribe.

#### Error Handling

An `Error` event handler can be added to receive `ErrorEventArgs` events.
```C#
cache.Error += (s, e) => { /* ... */ };
```

## Order Book Cache
Use an [`IOrderBookCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IOrderBookCache.cs) (with an [`IDepthWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/WebSocket/Client/IDepthWebSocketClient.cs)) to create a real-time, synchronized order book for a symbol. Refer to the BinanceMarketDepth sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceMarketDepth/Program.cs).

```C#
// Initialize cache.
var cache = new DepthWebSocketCache();

// Subscribe cache to symbol with limit and callback (begin streaming).
// NOTE: If no limit is provided (or limit = 0) then the order book is initialized with
//       limit = 1000 and the diff. depth stream is used to keep order book up-to-date.
cache.Subscribe(symbol, limit, evt => {
    // Handle order book event for symbol.
});

// ...

// Unsubscribe cache (end streaming).
cache.Unsubscribe();
```

Optionally, add an `Update` event handler that receives [`OrderBookCacheEventArgs`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/Events/OrderBookCacheEventArgs.cs) events.

```C#
cache.Update += (s, e) => { /* ... */ };
```

### Advanced Usage
<details><summary>View an example of instantiating the internal components of the web socket cache.</summary>
<p>

```C#
// Initialize cache.
var cache = new OrderBookCache();

// Initialize stream.
var webSocket = new BinanceWebSocketStream();

// Initialize controller.
using (var controller = new RetryTaskController(webSocket.StreamAsync))
{
	// Optionally, add error event handler.
    controller.Error += (s, e) => { /* ... */ };

    // Subscribe to symbol with optional callback.
    cache.Subscribe(symbol, limit, evt => {
        // Handle order book event for symbol.
    });

    // Set stream URI using cache subscribed streams.
    webSocket.Uri = BinanceWebSocketStream.CreateUri(cache);
    // NOTE: This must be done after cache subscribe.

    // Route stream messages to cache.
    webSocket.Message += (s, e) => cache.HandleMessage(e.Subject, e.Json);

    // Begin streaming.
    controller.Begin();

    // ...

	// End streaming.
    await controller.CancelAsync();
}
```

</p>
</details>

## Aggregate Trade Cache
Use an [`IAggregateTradeCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/IAggregateTradeCache.cs) (with an [`IAggregateTradeWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/WebSocket/Client/IAggregateTradeWebSocketClient.cs)) to create a real-time, synchronized trade history for a symbol. Refer to the BinanceTradeHistory sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinanceTradeHistory/Program.cs).

```C#
// Initialize cache.
var cache = new AggregateTradeWebSocketCache();

// Subscribe cache to symbol with limit and callback (begin streaming).
cache.Subscribe(symbol, limit, evt => {
    // Handle aggregate trade event for symbol.
});

// ...

// Unsubscribe cache (end streaming).
cache.Unsubscribe();
```

Optionally, add an `Update` event handler that receives [`AggregateTradeCacheEventArgs`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/Events/AggregateTradeCacheEventArgs.cs) events.

```C#
cache.Update += (s, e) => { /* ... */ };
```

### Advanced Usage
<details><summary>View an example of instantiating the internal components of the web socket cache.</summary>
<p>

```C#
// Initialize cache.
var cache = new AggregateTradeCache();

// Initialize stream.
var webSocket = new BinanceWebSocketStream();

// Initialize controller.
using (var controller = new RetryTaskController(webSocket.StreamAsync))
{
	// Optionally, add error event handler.
    controller.Error += (s, e) => { /* ... */ };

    // Subscribe to symbol with optional callback.
    cache.Subscribe(symbol, limit, evt => {
        // Handle aggregate trade event for symbol.
    });

    // Set stream URI using cache subscribed streams.
    webSocket.Uri = BinanceWebSocketStream.CreateUri(cache);
    // NOTE: This must be done after cache subscribe.

    // Route stream messages to cache.
    webSocket.Message += (s, e) => cache.HandleMessage(e.Subject, e.Json);

    // Begin streaming.
    controller.Begin();

    // ...

	// End streaming.
    await controller.CancelAsync();
}
```

</p>
</details>

##  Trade Cache
Use an [`ITradeCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/ITradeCache.cs) (with an [`ITradeWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/WebSocket/Client/ITradeWebSocketClient.cs)) to create a real-time, synchronized trade history for a symbol.

```C#
// Initialize cache.
var cache = new TradeWebSocketCache();

// Subscribe cache to symbol with limit and callback (begin streaming).
cache.Subscribe(symbol, limit, evt => {
    // Handle trade event for symbol.
});

// ...

// Unsubscribe cache (end streaming).
cache.Unsubscribe();
```

Optionally, add an `Update` event handler that receives [`TradeCacheEventArgs`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/Events/TradeCacheEventArgs.cs) events.

```C#
cache.Update += (s, e) => { /* ... */ };
```

### Advanced Usage
<details><summary>View an example of instantiating the internal components of the web socket cache.</summary>
<p>

```C#
// Initialize cache.
var cache = new TradeCache();

// Initialize stream.
var webSocket = new BinanceWebSocketStream();

// Initialize controller.
using (var controller = new RetryTaskController(webSocket.StreamAsync))
{
	// Optionally, add error event handler.
    controller.Error += (s, e) => { /* ... */ };

    // Subscribe to symbol with optional callback.
    cache.Subscribe(symbol, limit, evt => {
        // Handle trade event for symbol.
    });

    // Set stream URI using cache subscribed streams.
    webSocket.Uri = BinanceWebSocketStream.CreateUri(cache);
    // NOTE: This must be done after cache subscribe.

    // Route stream messages to cache.
    webSocket.Message += (s, e) => cache.HandleMessage(e.Subject, e.Json);

    // Begin streaming.
    controller.Begin();

    // ...

	// End streaming.
    await controller.CancelAsync();
}
```

</p>
</details>

## Candlestick Cache
Use an [`ICandlestickCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/ICandlestickCache.cs) (with an [`ICandlestickWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/WebSocket/Client/ICandlestickWebSocketClient.cs)) to create a real-time, synchronized price chart for a symbol. Refer to the BinancePriceChart sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/BinancePriceChart/Program.cs).

```C#
// Initialize cache.
var cache = new CandlestickWebSocketCache();

// Subscribe cache to symbol with interval and callback (begin streaming).
cache.Subscribe(symbol, interval, evt => {
    // Handle candlestick event for symbol.
});

// ...

// Unsubscribe cache (end streaming).
cache.Unsubscribe();
```

Optionally, add an `Update` event handler that receives [`CandlestickCacheEventArgs`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/Events/CandlestickCacheEventArgs.cs) events.

```C#
cache.Update += (s, e) => { /* ... */ };
```

### Advanced Usage
<details><summary>View an example of instantiating the internal components of the web socket cache.</summary>
<p>

```C#
// Initialize cache.
var cache = new CandlestickCache();

// Initialize stream.
var webSocket = new BinanceWebSocketStream();

// Initialize controller.
using (var controller = new RetryTaskController(webSocket.StreamAsync))
{
	// Optionally, add error event handler.
    controller.Error += (s, e) => { /* ... */ };

    // Subscribe to symbol with optional callback.
    cache.Subscribe(symbol, interval, evt => {
        // Handle candlestick event for symbol.
    });

    // Set stream URI using cache subscribed streams.
    webSocket.Uri = BinanceWebSocketStream.CreateUri(cache);
    // NOTE: This must be done after cache subscribe.

    // Route stream messages to cache.
    webSocket.Message += (s, e) => cache.HandleMessage(e.Subject, e.Json);

    // Begin streaming.
    controller.Begin();

    // ...

	// End streaming.
    await controller.CancelAsync();
}
```

</p>
</details>

##  24-Hour Statistics Cache
Use an [`ISymbolStatisticsCache`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/ISymbolStatisticsCache.cs) (with an [`ISymbolStatisticsWebSocketClient`](https://github.com/sonvister/Binance/blob/master/src/Binance/WebSocket/Client/ISymbolStatisticsWebSocketClient.cs)) to create a real-time, synchronized 24-hour statistics history for a symbol. Refer to the Binance24HourStatistics sample for an [additional example](https://github.com/sonvister/Binance/blob/master/samples/Binance24HourStatistics/Program.cs).

```C#
// Initialize cache.
var cache = new SymbolStatisticsWebSocketCache();

// Subscribe cache to symbol with limit and callback (begin streaming).
cache.Subscribe(symbol, evt => {
    // Handle 24-hour statistics event for symbol.
});

// ...

// Unsubscribe cache (end streaming).
cache.Unsubscribe();
```

Optionally, add an `Update` event handler that receives [`SymbolStatisticsCacheEventArgs`](https://github.com/sonvister/Binance/blob/master/src/Binance/Cache/Events/SymbolStatisticsCacheEventArgs.cs) events.

```C#
cache.Update += (s, e) => { /* ... */ };
```

### Advanced Usage
<details><summary>View an example of instantiating the internal components of the web socket cache.</summary>
<p>

```C#
// Initialize cache.
var cache = new SymbolStatisticsCache();

// Initialize stream.
var webSocket = new BinanceWebSocketStream();

// Initialize controller.
using (var controller = new RetryTaskController(webSocket.StreamAsync))
{
	// Optionally, add error event handler.
    controller.Error += (s, e) => { /* ... */ };

    // Subscribe to symbol with optional callback.
    cache.Subscribe(symbol, evt => {
        // Handle symbol statistics event for symbol.
    });

    // Set stream URI using cache subscribed streams.
    webSocket.Uri = BinanceWebSocketStream.CreateUri(cache);
    // NOTE: This must be done after cache subscribe.

    // Route stream messages to cache.
    webSocket.Message += (s, e) => cache.HandleMessage(e.Subject, e.Json);

    // Begin streaming.
    controller.Begin();

    // ...

	// End streaming.
    await controller.CancelAsync();
}
```

</p>
</details>
