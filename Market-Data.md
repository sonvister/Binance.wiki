### Market Data
For convenience, there are pre-defined static symbols (e.g. BTC_USDT) in the [`Symbol`](https://github.com/sonvister/Binance/blob/master/src/Binance/Symbol.cs) class and static assets in the [`Asset`](https://github.com/sonvister/Binance/blob/master/src/Binance/Asset.cs) class. These static assets and symbols are provided for reference and are updated with each release using the `BinanceCodeGenerator` tool. To update the assets and symbols at runtime, use `Symbol.UpdateCacheAsync(api)`.

NOTE: Binance adds new traiding pairs regularly, it is not a goal of this project to create a new release just to update the static assets and symbols.

#### Order Book
Get the [order book](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBook.cs) (depth of market) for a symbol with optional limit [5, 10, 20, 50, 100, 500, 1000] (default: 100).
```C#
var book = await api.GetOrderBookAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBook.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#order-book)

#### Trades
Get latest trades for a symbol with optional limit [1-500] (default 500).
```C#
var trades = await api.GetTradesAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTrades.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#recent-trades-list)

#### Historical Trades
Get older trades from a trade ID (inclusive) for a symbol with optional limit [1-500] (default 500).

NOTE: The associated API endpoint has a 'MARKET_DATA' security level and requires sending a valid API-Key (*API-Secret is not required*).
```C#
var trades = await api.GetTradesFromAsync(user, Symbol.BTC_USDT, trade.Id);
    // or...
var trades = await api.GetTradesFromAsync("API-Key", Symbol.BTC_USDT, trade.Id)
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTradesFrom.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#old-trade-lookup-market_data)

#### Aggregate Trades
Get latest compressed/[aggregate trades](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/AggregateTrade.cs) for a symbol with optional limit [1-500] (default 500).

Trades that fill at the same time, from the same order, with the same price will have an aggregate quantity.
```C#
var trades = await api.GetAggregateTradesAsync(Symbol.BTC_USDT);
```

Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTrades.cs).

Get latest aggregate trades from aggregate trade ID (*inclusive*).

```C#
var trades = await api.GetAggregateTradesFromAsync(Symbol.BTC_USDT, aggregateTradeId);
    // or...
var trades = await api.GetAggregateTradesFromAsync(Symbol.BTC_USDT, aggregateTrade);
```

Sample console application [example from trade ID](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesFrom.cs).

Get aggregate trades within a time range (*inclusive*).

```C#
var trades = await api.GetAggregateTradesFromAsync(Symbol.BTC_USDT, startDateTime, endDateTime);
```

Sample console application [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesIn.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#compressedaggregate-trades-list)

#### Candlesticks (K-Lines)
Get [candlesticks](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/Candlestick.cs) for a symbol with optional limit [1-500] (default: 500).
```C#
var candles = await api.GetCandlesticksAsync(Symbol.BTC_USDT, CandlestickInterval.Hour);
```
Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticks.cs).

Get candlesticks within a time range (*inclusive*).

```C#
var candles = await api.GetCandlesticksAsync(Symbol.BTC_USDT, CandlestickInterval.Hour, startDateTime, endDateTime);
```
Sample console application [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticksIn.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#klinecandlestick-data)

#### 24-hour Statistics
Get the [24-hour statistics](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/SymbolStatistics.cs) for one or all symbols.

Get 24-hour statistics for a symbol.
```C#
var stats = await api.Get24HourStatisticsAsync(Symbol.BTC_USDT);
```

Get 24-hour statistics for all symbols.
```C#
var stats = await api.Get24HourStatisticsAsync();
```

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Get24HourStatistics.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#24hr-ticker-price-change-statistics)

#### Prices
Get current [price](src/Binance/Market/SymbolPrice.cs) for one or all symbols.

Get lastest price for a symbol.
```C#
var price = await api.GetPriceAsync(Symbol.BTC_USDT);
```

Get latest price for all symbols.
```C#
var prices = await api.GetPricesAsync();
```

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetPrices.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#symbol-price-ticker)

#### Order Book Tops
Get best, [top price and quantity](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBookTop.cs) on the order book for one or all symbols.

Get order book top for a symbol.
```C#
var top = await api.GetOrderBookTopAsync(Symbol.BTC_USDT);
```

Get order book top for all symbols.
```C#
var tops = await api.GetOrderBookTopsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBookTops.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#symbol-order-book-ticker)

#### Symbols
Get a list of all *current* symbols.
```C#
var symbols = await api.GetSymbolsAsync();
```

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Symbols.cs).
