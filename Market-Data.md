### Market Data
There are pre-defined constant symbols in the static [`Symbol`](https://github.com/sonvister/Binance/blob/master/src/Binance/Symbol.cs) class.
#### Order Book
Get the [order book](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBook.cs) (depth of market) for a symbol with optional limit [5, 10, 20, 50, 100, 200, 500].
```c#
var book = await api.GetOrderBookAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBook.cs).

#### Trades
Get compressed/[aggregate trades](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/AggregateTrade.cs) for a symbol with optional limit [1-500]. \
Trades that fill at the same time, from the same order, with the same price will have an aggregate quantity.
```c#
var trades = await api.GetTradesAsync(Symbol.BTC_USDT);
```
Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTrades.cs), [example from trade ID](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesFrom.cs), [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAggregateTradesIn.cs).

#### Candlesticks
Get [candlesticks](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/Candlestick.cs) for a symbol with optional limit [1-500].
```c#
var candles = await api.GetCandlesticksAsync(Symbol.BTC_USDT, CandlestickInterval.Hour);
```
Sample console application [example with limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticks.cs), [example with time range](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetCandlesticksIn.cs).

#### 24-hour Statistics
Get the [24-hour statistics](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/Symbol24HourStatistics.cs) for a symbol.
```c#
var stats = await api.Get24HourStatisticsAsync(Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Get24HourStatistics.cs).

#### Prices
Get current [prices](src/Binance/Market/SymbolPrice.cs) for all symbols.
```c#
var prices = await api.GetPricesAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetPrices.cs).

#### Order Book Tops
Get best, [top price and quantity](https://github.com/sonvister/Binance/blob/master/src/Binance/Market/OrderBookTop.cs) on the order book for all symbols.
```c#
var tops = await api.GetOrderBookTopsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrderBookTops.cs).

#### Symbols
Get a list of all *current* symbols.
```c#
var symbols = await api.SymbolsAsync();
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Symbols.cs).
