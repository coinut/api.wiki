## Spot Trading

### Fetch instrument list
#### Request
```json
{"request": "inst_list", "sec_type": "SPOT", "nonce": 391166762}
```

#### Response
```json
{
  "SPOT": {
    "LTCBTC": [
      {
        "base": "LTC",
        "inst_id": 1,
        "quote": "BTC"
      }
    ],
    "ETHBTC": [
      {
        "quote": "BTC",
        "base": "ETH",
        "inst_id": 2
      }
    ]
  },
  "nonce": 391166762,
  "reply": "inst_list",
  "status": [
    "OK"
  ]
}
```

### Submit orders
#### Request
```json
{  
   "request":"new_order",
   "nonce": 956475204,
   "inst_id":1,
   "price":"750.581",
   "qty":0.01,
   "client_ord_id":50001345,
   "side":"SELL"
}
```
* inst_id is the id of the instrument returned by the inst_list API. 
* client_ord_id is an arbitrary uint32_t integer that is used by the client to identify the order
* price is the price for a limit order. Market orders need no "price" field. 
* side BUY/SELL

#### Response
```json
```
Check open orders

To check user's open orders for one instrument:

{"request": "user_open_orders", "nonce": 1234, "inst_id": 1}
{
    "nonce": 237368387,
    "reply": "user_open_orders",
    "status": [
        "OK"
    ],
    "orders": [
        {
            "order_id": 35,
            "open_qty": "0.01000000",
            "price": "750.58200000",
            "inst_id": 1,
            "filled_cost": "0.00000000",
            "client_ord_id": 4,
            "timestamp": 1481138766081720,
            "qty": "0.01000000",
            "side": "BUY"
        },
        {
            "order_id": 30,
            "open_qty": "0.01000000",
            "price": "750.58100000",
            "inst_id": 1,
            "filled_cost": "0.00000000",
            "client_ord_id": 4,
            "timestamp": 1481137697919617,
            "qty": "0.01000000",
            "side": "BUY"
        },
        {
            "order_id": 31,
            "open_qty": "0.01000000",
            "price": "750.58100000",
            "inst_id": 1,
            "filled_cost": "0.00000000",
            "client_ord_id": 4,
            "timestamp": 1481137721172185,
            "qty": "0.01000000",
            "side": "BUY"
        },
    ]
}
Cancel an order

To cancel an order, use the following request

{"request":"cancel_order","inst_id":1,"order_id":39,"nonce":547201672}
If successful, the result is similar to following

  {
    "nonce": 547201672,
    "reply": "cancel_order",
    "status": [
      "OK"
    ]
  }
Show orderbooks in realtime

We also need to show the bid and ask orderbooks on the website in real time. It can be done in the following way: First, submit the following request:

{"request":"inst_order_book","inst_id":1, "subscribe": true, "nonce":704114816}
The server will immediately return a snapshot of the current orderbook as the following:

{ 
  "buy":
   [ { "count": 7, "price": "750.00000000", "qty": "0.07000000" },
     { "count": 1, "price": "751.00000000", "qty": "0.01000000" },
     { "count": 1, "price": "751.34500000", "qty": "0.01000000" } ],
  "sell":
   [ { "count": 6, "price": "750.58100000", "qty": "0.06000000" },
     { "count": 1, "price": "750.58200000", "qty": "0.01000000" },
     { "count": 1, "price": "750.58300000", "qty": "0.01000000" } ],
  "inst_id": 1,
  "nonce": 704114816,
  "reply": "inst_order_book",
  "status": [ "OK" ] 
}
After that, whenever the orderbook changes, the server will push incremental updates:

{ "count": 7,
  "inst_id": 1,
  "price": "750.58100000",
  "qty": "0.07000000",
  "reply": "inst_order_book_update",
  "side": "BUY",
  "trans_id": 169384 
}
To use the increment, first find an entry in the original orderbook with the same price, and then replace that entry with this new update if qty is not 0. If qty is 0, the original entry needs to be deleted. If no such entry is found, insert this update into the original orderbook.

Get trades update

Trades should be updated in realtime on the trading page. To achieve that, submit the following request.

{"request":"inst_trade","inst_id":1,"nonce":450319518}
A snapshot will be returned immediately from the server.

{
  "nonce": 450319518,
  "reply": "inst_trade",
  "status": [
    "OK"
  ],
  "trades": [
    {
      "price": "750.00000000",
      "qty": "0.01000000",
      "side": "BUY",
      "timestamp": 1481193563288963,
      "trans_id": 169514
    },
    {
      "price": "750.00000000",
      "qty": "0.01000000",
      "side": "BUY",
      "timestamp": 1481193345279104,
      "trans_id": 169510
    },
    {
      "price": "750.00000000",
      "qty": "0.01000000",
      "side": "BUY",
      "timestamp": 1481193333272230,
      "trans_id": 169506
    },
    {
      "price": "750.00000000",
      "qty": "0.01000000",
      "side": "BUY",
      "timestamp": 1481193007342874,
      "trans_id": 169502
    }]   
}
And updates will come after that (Some updates may come before the snapshot. Sort them according to trans_id):

{
  "inst_id": 1,
  "price": "750.58300000",
  "reply": "inst_trade_update",
  "side": "BUY",
  "timestamp": 0,
  "trans_id": 169478
}
Get user history trades

Use the following query, where start and limit are for pagination.

{"request":"trade_history","inst_id":1,"start":1,"limit":2,"nonce":326181726}
The following is an reply example.

{"request":"trade_history","inst_id":1,"start":1,"limit":2,"nonce":326181726}
{
  "nonce": 326181726,
  "reply": "trade_history",
  "status": [
    "OK"
  ],
  "total_number": 7,
  "trades": [
    {
      "order": {
        "client_ord_id": 4,
        "filled_cost": "0.00000000",
        "inst_id": 1,
        "open_qty": "0.00000000",
        "order_id": 48,
        "price": "750.58100000",
        "qty": "0.01000000",
        "side": "BUY",
        "timestamp": 1481193563288963
      },
      "price": "750.00000000",
      "qty": "0.01000000",
      "timestamp": 1481193563288963,
      "trans_id": 169514
    },
    {
      "order": {
        "client_ord_id": 4,
        "filled_cost": "0.00000000",
        "inst_id": 1,
        "open_qty": "0.00000000",
        "order_id": 47,
        "price": "750.58100000",
        "qty": "0.01000000",
        "side": "BUY",
        "timestamp": 1481193345279104
      },
      "price": "750.00000000",
      "qty": "0.01000000",
      "timestamp": 1481193345279104,
      "trans_id": 169510
    }
  ]
}
Get realtime ticks

Request:

{"request":"inst_tick","inst_id":1, "subscribe": true, "nonce":615146544}
Reply:

{
  "highest_buy": "750.58100000",
  "inst_id": 1,
  "last": "752.00000000",
  "lowest_sell": "752.00000000",
  "open_interest": "0.00000000",
  "reply": "inst_tick",
  "timestamp": 1481355058109705,
  "trans_id": 170064,
  "volume": "0.07650000"
}

Derivative Trading

Derivative trading uses almost the same APIs as spot trading. However, there are a few more APIs specific to derivative trading.

Retrieve users' open positions:

{"request": "user_open_positions", "inst_id": 65971}
where "inst_id" can be replaced by instrument properties to form a more general query. Those properties can be: sec_type, asset, expiry_time, strike, contract_size, and option_type.

For example, to query the user's option positions instead of future/binary option positions, the following request can be used.

{"request": "user_open_positions", "sec_type": "OPTOIN"}
The reply is like the following:

{
    "nonce": 590172445,
    "positions": [
        {
            "position_id": 1,
            "cost": "0.01000000",
            "qty": "1.00000000",
            "open_timestamp": 1481527299023844,
            "inst_id": 65971
        }
    ],
    "status": [
        "OK"
    ],
    "trans_id": 495852,
    "reply": "user_open_positions"
}
Get the underlying index ticks

The Bitcoin price used for settling the derivatives is indicated by XBTCUSD. It's an aggregation of all major Bitcoin exchanges's prices. We use such an index insead of the spot price in our exchange mainly because such an index incorporates the liquidity of all other major exchanges and thus is much harder to manipulate than our spot price.

The following API subscribe to realtime updates of XBTCUSD. To obtain the tick once instead of subscribing, remove the "subscribe" field.

{"request":"index_tick","asset":"XBTCUSD", "subscrube": true, "nonce":943640764}
Ticks like the following will be streamed through websocket to the clients.

{ "asset": "XBTCUSD",
  "price": "779.20722200",
  "reply": "index_tick",
  "timestamp": 1481768258595336 }
To unsubscribe from the updates, use the following:

{"request":"index_tick","asset":"XBTCUSD", "subscribe": false, "nonce":943640764}
Get Option Chain

An option chain is simply a listing of all the put and call option strike prices along with their premiums for a given maturity period. The majority of online brokers and stock trading platforms display option quotes in the form of an option chain. The table on the current home page is an option chain.

To get an option chain, the following request can be used:

{"request":"option_chain","sec_type":"BINARY_OPTION","asset":"XBTCUSD","expiry_time":1481889600000000, "subscribe": true, "nonce":779772099}
First, a snapshot will be sent to the client:

{
  "status": [
    "OK"
  ]
  "expiry_time": 1481889600000000,
  "nonce": 779772099,
  "reply": "option_chain",
  "sec_type": "BINARY_OPTION",
  "asset": "XBTCUSD",
  "entries": [
    {
      "CALL": {
        "highest_buy": "0.00000000",
        "inst_id": 472619,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "PUT": {
        "highest_buy": "0.00000000",
        "inst_id": 472620,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "strike": "700.00000000"
    },
    {
      "CALL": {
        "highest_buy": "0.00000000",
        "inst_id": 472621,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "PUT": {
        "highest_buy": "0.00000000",
        "inst_id": 472622,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "strike": "701.00000000"
    },
    {
      "CALL": {
        "highest_buy": "0.00000000",
        "inst_id": 472623,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "PUT": {
        "highest_buy": "0.00000000",
        "inst_id": 472624,
        "last": "0.00000000",
        "lowest_sell": "0.00000000",
        "open_interest": "0.00000000",
        "volume": "0.00000000"
      },
      "strike": "702.00000000"
    }
  ]
}
where every entry in the option chain describes both a call and a put of the same strike price.

After that, incremental updates will be sent as the following:

{
  "asset": "XBTCUSD",
  "expiry_time": 1481889600000000,
  "highest_buy": "0.00000000",
  "inst_id": 472790,
  "last": "1.00000000",
  "lowest_sell": "1.00000000",
  "open_interest": "6.00000000",
  "reply": "option_chain_update",
  "sec_type": "BINARY_OPTION",
  "timestamp": 1481888526933966,
  "trans_id": 2766859,
  "volume": "6.00000000"
}
To unsubscribe from the option chain incremental updates, use the following:

{"request":"option_chain","sec_type":"BINARY_OPTION","asset":"XBTCUSD","expiry_time":1481889600000000, "subscribe": false, "nonce":7797712356}