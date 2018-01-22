### Market Data
For convenience, there are pre-defined static symbols (e.g. BTC_USDT) in the [`Symbol`](https://github.com/sonvister/Binance/blob/master/src/Binance/Symbol.cs) class and static assets in the [`Asset`](https://github.com/sonvister/Binance/blob/master/src/Binance/Asset.cs) class. These static assets and symbols are provided for reference and are updated with each release using the `BinanceCodeGenerator` tool. To update the assets and symbols at runtime, use `Symbol.UpdateCache()` and `Asset.UpdateCache()` with latest symbols from `IBinanceApi.GetSymbolsAsync()`.

NOTE: Binance adds new traiding pairs regularly, it is not a goal of this project to create a new release just to update the static assets and symbols.

#### Order Book
Get the [order book](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBook.cs) (depth of market) for a symbol with optional limit [5, 10, 20, 50, 100, 200, 500] (default: 100).
```c#
var book = await api.GetOrderBookAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBook.cs).

#### Trades
Get latest trades for a symbol with optional limit [1-500] (default 500).
```c#
var trades = await api.GetTradesAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTrades.cs).

#### Historical Trades
Get older trades from a trade ID (inclusive) for a symbol with optional limit [1-500] (default 500).

NOTE: The associated API endpoint has a 'MARKET_DATA' security level and requires sending a valid API key.
```c#
using (var user = new BinanceApiUser("<api key>"))
{
    var trades = await api.GetTradesFromAsync(user, Symbol.BTC_USDT, trade.Id);
}
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTradesFrom.cs).

#### Aggregate Trades
Get compressed/[aggregate trades](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/AggregateTrade.cs) for a symbol with optional limit [1-500] (default 500).

Trades that fill at the same time, from the same order, with the same price will have an aggregate quantity.
```c#
var trades = await api.GetAggregateTradesAsync(Symbol.BTC_USDT);
```
Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTrades.cs), [example from trade ID](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesFrom.cs), [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesIn.cs).

#### Candlesticks
Get [candlesticks](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/Candlestick.cs) for a symbol with optional limit [1-500] (default: 500).
```c#
var candles = await api.GetCandlesticksAsync(Symbol.BTC_USDT, CandlestickInterval.Hour);
```
Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticks.cs), [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticksIn.cs).

#### 24-hour Statistics
Get the [24-hour statistics](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/SymbolStatistics.cs) for one or all symbols.
```c#
// Get 24-hour statistics for a symbol.
var stats = await api.Get24HourStatisticsAsync(Symbol.BTC_USDT);

// Get 24-hour statistics for all symbols.
var stats = await api.Get24HourStatisticsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Get24HourStatistics.cs).

#### Prices
Get current [price](src/Binance/Market/SymbolPrice.cs) for one or all symbols.
```c#
// Get lastest price for a symbol.
var price = await api.GetPriceAsync(Symbol.BTC_USDT);

// Get latest price for all symbols.
var prices = await api.GetPricesAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetPrices.cs).

#### Order Book Tops
Get best, [top price and quantity](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBookTop.cs) on the order book for one or all symbols.
```c#
// Get orderbook top for a symbol.
var top = await api.GetOrderBookTopAsync(Symbol.BTC_USDT);

// Get orderbook top for all symbols.
var tops = await api.GetOrderBookTopsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBookTops.cs).

#### Symbols
Get a list of all *current* symbols.
```c#
var symbols = await api.GetSymbolsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Symbols.cs).
