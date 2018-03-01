### Account [<img align="right" src="https://github.com/sonvister/Binance/blob/master/images/register.png?raw=true" width="200px" />](https://www.binance.com/register.html?ref=10899093)

To use the following features of the API you must have a Binance account and create an API-Key. If you haven't already created an account, please use my Referral ID: **10899093** when you [Sign Up](https://www.binance.com/register.html?ref=10899093). It's an easy way to give back at no cost to you.

#### Limit Order
Create and place a new [*LIMIT* order](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/LimitOrder.cs).

NOTE: [Client orders](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/ClientOrder.cs) serve as a mutable order placeholder (*that can be validated and tested*). Only after the client order is placed successfully does an immutable [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) exist.
```C#
using (var user = new BinanceApiUser("API-Key", "API-Secret"))
{
    var order = await api.PlaceAsync(new LimitOrder(user)
    {
        Symbol = Symbol.BTC_USDT,
        Side = OrderSide.Buy,
        Quantity = 0.1m,
        Price = 10000
    });
}
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceLimitOrder.cs).

#### Market Order
Create and place a new [*MARKET* order](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/MarketOrder.cs). You do not set a price for Market orders.

NOTE: [Client orders](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/ClientOrder.cs) serve as a mutable order placeholder (*that can be validated and tested*). Only after that client order is placed does an immutable [`Order`](src/Binance/Account/Orders/Order.cs) exist.
```C#
using (var user = new BinanceApiUser("API-Key", "API-Secret"))
{
    var order = await api.PlaceAsync(new MarketOrder(user)
    {
        Symbol = Symbol.BTC_USDT,
        Side = OrderSide.Sell,
        Quantity = 0.1m
    });
}
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs).

#### Test Order
Create and *TEST* place a new order. An exception will be thrown if the order placement test fails.
```c#
using (var user = new BinanceApiUser("api-key", "api-secret"))
{
    try
    {
        await api.TestPlaceAsync(new MarketOrder(user)
        {
            Symbol = Symbol.BTC_USDT,
            Side = OrderSide.Sell,
            Quantity = 0.1m
        });
    }
    catch (BinanceApiException) { }
}
```
Sample console application [example LIMIT order](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceLimitOrder.cs), [example MARKET order](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs).

#### Query an Order
Get an order to determine current status. [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) lookup requires an order instance or the combination of a symbol and the order ID or original client order ID. If an order instance is provided, it will be updated in place in addition to being returned.
```c#
var order = await api.GetAsync(order); // use to update status in place.
    // or...
var order = await api.GetOrderAsync(user, Symbol.BTC_USDT, orderId);
    // or...
var order = await api.GetOrderAsync(user, Symbol.BTC_USDT, clientOrderId);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrCancelOrder.cs).

#### Cancel an Order
Cancel an order. [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) lookup requires an order instance or the combination of a symbol and the order ID or original client order ID.
```C#
await api.CancelAsync(order);
    // or...
await api.CancelOrderAsync(user, Symbol.BTC_USDT, orderId);
    // or...
await api.CancelOrderAsync(user, Symbol.BTC_USDT, clientOrderId);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrCancelOrder.cs).

#### Open Orders
Get all open [`orders`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) for a symbol with optional limit [1-500].
```C#
var orders = await api.GetOpenOrdersAsync(user, Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrders.cs).

#### Orders
Get all [`orders`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs); active, canceled, or filled with optional limit [1-500].
```C#
var orders = await api.GetOrdersAsync(user, Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrders.cs).

#### Account Information
Get current [account information](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/AccountInfo.cs).
```C#
var account = await api.GetAccountInfoAsync(user);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAccountInfo.cs).

#### Account Trades
Get [trades](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/AccountTrade.cs) for a specific account and symbol with optional limit [1-500].
```C#
var account = await api.GetAccountTradesAsync(user, Symbol.BTC_USDT);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetTrades.cs).

#### Withdraw
Submit a [withdraw request](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/WithdrawRequest.cs) ...*optionally donate to me* :)
```C#
await api.WithdrawAsync(new WithdrawRequest(user)
{
    Asset = Asset.BTC,
    Address = "3JjG3tRR1dx98UJyNdpzpkrxRjXmPfQHk9",
    Amount = 0.01m
});
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Withdraw.cs).

#### Deposit History
Get [deposit](src/Binance/Account/Deposit.cs) history.
```C#
var deposits = await api.GetDepositsAsync(user);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetDeposits.cs).

#### Withdrawal History
Get [withdrawal](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Withdrawal.cs) history.
```C#
var withdrawals = await api.GetWithdrawalsAsync(user);
```
Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetWithdrawals.cs).

#### User Stream Control
##### Start User Stream
Start a new user data stream.
```C#
var listenKey = await api.UserStreamStartAsync(user);
```

##### Keepalive User Stream
Ping a user data stream to prevent a timeout.
```C#
await api.UserStreamKeepAliveAsync(user, listenKey);
```

##### Close User Stream
Close a user data stream.
```C#
await api.UserStreamCloseAsync(user, listenKey);
```