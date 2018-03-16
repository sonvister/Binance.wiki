## Account API (*private*)[<img align="right" src="https://github.com/sonvister/Binance/blob/master/images/register.png?raw=true" width="200px" />](https://www.binance.com/register.html?ref=10899093)

To use the following features of the API you must have a Binance account and create an API-Key. If you haven't already created an account, please use my Referral ID: **10899093** when you [Sign Up](https://www.binance.com/register.html?ref=10899093) (*it's an easy way to give back at no cost to you*).

### Client Orders
A [`ClientOrder`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/ClientOrder.cs) serves as a mutable order placeholder (*that can be validated and tested*). Only after the `ClientOrder` is placed successfully does an immutable [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) exist.

#### Validating
To validate a `ClientOrder` there are a couple of `ClientOrder` extension methods available: `IsValid()` and `Validate()`. The former returns a `bool` result and the later throws an exception with a message. Both use the cached `Symbol` information to determine, among other things, if the `ClientOrder.Quantity` will pass the 'LOT_SIZE' filter for a symbol.

*NOTE*: The static asset/symbol information is only as recent as the latest build, but it can be [updated](https://github.com/sonvister/Binance/wiki#assets-and-symbols).

Reference: [Official Binance API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#filters)

#### Formatting Data

To modify the quantity or price in order to pass validation (*and Binance filters*) there are 3 extension methods on `InclusiveRange` (e.g. `symbol.Quantity`, `symbol.Price`): [`GetUpperValidValue()`](https://github.com/sonvister/Binance/blob/master/src/Binance/Extensions/InclusiveRangeExtensions.cs), [`GetValidValue()`](https://github.com/sonvister/Binance/blob/master/src/Binance/Extensions/InclusiveRangeExtensions.cs), and [`GetLowerValidValue()`](https://github.com/sonvister/Binance/blob/master/src/Binance/Extensions/InclusiveRangeExtensions.cs). The comments provide additional details on how each method works.

#### Test Placement
Create and *TEST* place a new order. An exception will be thrown if the order placement test fails.
```c#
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
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application example [TEST Limit](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceLimitOrder.cs) order, example [TEST Market](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs) order.

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#test-new-order-trade)

### Limit Order
Create and place a new [Limit](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/LimitOrder.cs) order.

```C#
var order = await api.PlaceAsync(new LimitOrder(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Buy,
    Quantity = 0.1m,
    Price = 10000
});
```
A [Limit-Maker](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/LimitMakerOrder.cs) order is a Limit order that will be rejected if it would immediately match and trade as a taker. It is the same as creating a 'post-only' limit order.

```C#
var order = await api.PlaceAsync(new LimitMakerOrder(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Buy,
    Quantity = 0.1m,
    Price = 10000
});
```

*NOTE*: For simplicity, [exception handling](https://github.com/sonvister/Binance/wiki/Exception-Handling) and [authentication](https://github.com/sonvister/Binance/wiki/Authentication) are not shown in these examples.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceLimitOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-endpoints)

#### Stop Order (*Limit*)
Create and place a new [Stop-Loss-Limit](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/StopLossLimitOrder.cs) or [Take-Profit-Limit](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/TakeProfitLimitOrder.cs) order. Stop-Loss-Limit and Take-Profit-Limit will execute a Limit order when the `StopPrice` is reached.

```C#
var order = await api.PlaceAsync(new StopLossLimit(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Sell,
    Quantity = 0.1m,
    Price = 9000,
    StopPrice = 10000
});
```

```C#
var order = await api.PlaceAsync(new TakeProfitLimit(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Sell,
    Quantity = 0.1m,
    Price = 11000,
    StopPrice = 10000
});
```

*NOTE*: For simplicity, [exception handling](https://github.com/sonvister/Binance/wiki/Exception-Handling) and [authentication](https://github.com/sonvister/Binance/wiki/Authentication) are not shown in these examples.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-endpoints)

### Market Order
Create and place a new [Market](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/MarketOrder.cs) order. You do not set a price for Market orders, you *take* what is on the order book.

```C#
var order = await api.PlaceAsync(new MarketOrder(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Sell,
    Quantity = 0.1m
});
```

*NOTE*: For simplicity, [exception handling](https://github.com/sonvister/Binance/wiki/Exception-Handling) and [authentication](https://github.com/sonvister/Binance/wiki/Authentication) are not shown in these examples.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-endpoints)

#### Stop Order (*Market*)
Create and place a new [Stop-Loss](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/StopLossOrder.cs) or [Take-Profit](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/TakeProfitOrder.cs) order. Stop-Loss and Take-Profit will execute a Market order when the `StopPrice` is reached.

```C#
var order = await api.PlaceAsync(new StopLoss(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Sell,
    Quantity = 0.1m,
    StopPrice = 10000
});
```

```C#
var order = await api.PlaceAsync(new TakeProfit(user)
{
    Symbol = Symbol.BTC_USDT,
    Side = OrderSide.Sell,
    Quantity = 0.1m,
    StopPrice = 10000
});
```

*NOTE*: For simplicity, [exception handling](https://github.com/sonvister/Binance/wiki/Exception-Handling) and [authentication](https://github.com/sonvister/Binance/wiki/Authentication) are not shown in these examples.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/PlaceMarketOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-endpoints)

### Query an Order
Get an order to determine current status. [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) lookup requires an `Order` instance or the combination of a symbol and the order ID or the client order ID. If an `Order` instance is provided, it will be updated in place in addition to being returned.
```c#
var order = await api.GetAsync(order);
    // or...
var order = await api.GetOrderAsync(user, Symbol.BTC_USDT, orderId);
    // or...
var order = await api.GetOrderAsync(user, Symbol.BTC_USDT, clientOrderId);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrCancelOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#query-order-user_data)

### Cancel an Order
Cancel an order. [`Order`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) lookup requires an `Order` instance or the combination of a symbol and the order ID or the client order ID.
```C#
await api.CancelAsync(order);
    // or...
await api.CancelOrderAsync(user, Symbol.BTC_USDT, orderId);
    // or...
await api.CancelOrderAsync(user, Symbol.BTC_USDT, clientOrderId);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrCancelOrder.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#cancel-order-trade)

### Open Orders
Get all open [`orders`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) for a symbol with optional limit [1-500].
```C#
var orders = await api.GetOpenOrdersAsync(user, Symbol.BTC_USDT);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrders.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#current-open-orders-user_data)

### Cancel All Open Orders
Extension that combines get all open orders for a symbol or all symbols with cancel.
```C#
var cancelOrderIds = await api.CancelAllOrdersAsync(user, Symbol.BTC_USDT);
    // or...
var cancelOrderIds = await api.CancelAllOrdersAsync(user);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/CancelAllOrders.cs).

### Orders
Get all [`orders`](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Orders/Order.cs) active, canceled, or filled with optional limit [1-500].
```C#
var orders = await api.GetOrdersAsync(user, Symbol.BTC_USDT);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetOrders.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#all-orders-user_data)

### Account Information
Get current [account information](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/AccountInfo.cs).
```C#
var account = await api.GetAccountInfoAsync(user);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAccountInfo.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-information-user_data)

### Account Trades
Get [account trades](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/AccountTrade.cs) for a specific account and symbol with optional limit [1-500].
```C#
var account = await api.GetAccountTradesAsync(user, Symbol.BTC_USDT);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAccountTrades.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#account-trade-list-user_data)

### Order Account Trades
Extension that uses get account trades to lookup account trades associated with an `Order`.

*NOTE*: This method must query all account trades for a symbol.

```C#
var account = await api.GetAccountTradesAsync(user, order);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetAccountTrades.cs).

### Withdraw
Submit a [withdraw request](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/WithdrawRequest.cs) ...*optionally donate to me* :)
```C#
await api.WithdrawAsync(new WithdrawRequest(user)
{
    Asset = Asset.BTC,
    Address = "3JjG3tRR1dx98UJyNdpzpkrxRjXmPfQHk9",
    Amount = 0.01m,
    Name = "Donate"
});
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/Withdraw.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#withdraw)

### Deposit History
Get [deposit](src/Binance/Account/Deposit.cs) history.
```C#
var deposits = await api.GetDepositsAsync(user);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetDeposits.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#deposit-history-user_data)

### Withdrawal History
Get [withdrawal](https://github.com/sonvister/Binance/blob/master/src/Binance/Account/Withdrawal.cs) history.
```C#
var withdrawals = await api.GetWithdrawalsAsync(user);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetWithdrawals.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#withdraw-history-user_data)

### Deposit Address
Get deposit address for an asset.
```C#
var address = await api.GetDepositAddressAsync(user, Asset.BTC);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetDepositAddress.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#deposit-address-user_data)

### Account Status
Get account status.
```C#
var status = await api.GetAccountStatusAsync(user);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Sample console application [example](https://github.com/sonvister/Binance/blob/master/samples/BinanceConsoleApp/Controllers/GetStatus.cs).

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/wapi-api.md#account-status-user_data)

### User Stream Control
These methods are utilized by the `IUserDataWebSocketManager` service.

#### Start User Stream
Start a new user data stream.
```C#
var listenKey = await api.UserStreamStartAsync(user);
    // or...
var listenKey = await api.UserStreamStartAsync("API-Key");
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#start-user-data-stream-user_stream)\
Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/user-data-stream.md#create-a-listenkey)

#### Keepalive User Stream
Ping a user data stream to prevent a timeout.
```C#
await api.UserStreamKeepAliveAsync(user, listenKey);
    // or...
await api.UserStreamKeepAliveAsync("API-Key", listenKey);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#keepalive-user-data-stream-user_stream)\
Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/user-data-stream.md#pingkeep-alive-a-listenkey)

#### Close User Stream
Close a user data stream.
```C#
await api.UserStreamCloseAsync(user, listenKey);
    // or...
await api.UserStreamCloseAsync("API-Key", listenKey);
```

*NOTE*: For simplicity, [authentication](https://github.com/sonvister/Binance/wiki/Authentication) is not shown in this example.

Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md#close-user-data-stream-user_stream)\
Reference: [Binance Official API](https://github.com/binance-exchange/binance-official-api-docs/blob/master/user-data-stream.md#close-a-listenkey)
