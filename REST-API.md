## Table of Contents
* [Connection](#connection)
* [Authentication](#authentication)
* [APIs](#apis)

## Connection
Endpoint: https://api.coinut.com

You can also choose from the following servers the fastest one. 
* Asia: https://api-as.coinut.com
* North/South America: https://api-na.coinut.com
* Europe/Middle East/Africa: https://api-eu.coinut.com

## Authentication
Our REST APIs use HMAC-SHA256 to authenticate users. To authenticate, simply put your username and signature in the HTTP header part:
```
X-USER: <your username> 
X-SIGNATURE: HMAC-SHA256(<your api key>, payload)
```
Your API key can be found on the Settings page, and you should never disclose it to anyone else. To verify your HMAC-SHA256 function, check this example
```
HMAC-SHA256('b45e65ff-d4c4-433c-b032-093423b1aaa4', '{"nonce":3062542,"request":"user_balance"}') = 'd1893b047c4f2f39a229eff4342c1a5c3717cddea01fdfd996199a9bb95f58ea'
```
For Python2.7 or Python 3, you can use the following sample code to obtain the above signature.
```
import hmac
import hashlib
signature = hmac.new(key='b45e65ff-d4c4-433c-b032-093423b1aaa4'.encode('utf-8'), msg='{"nonce":3062542,"request":"user_balance"}'.encode('utf-8'), digestmod=hashlib.sha256).hexdigest()
```

The payloads for APIs that require authentication are JSON dictionaries. For your security, you should put a nonce field in the dictionary with a monotonically increasing integer value to avoid replay attack. 

## APIs
Our REST APIs contain all [Websocket APIs](https://github.com/coinut/api/wiki/Websocket-API). The only difference is that our REST APIs do not support incremental updates. Therefore, all `subscribe` fields in the [Websocket APIs](https://github.com/coinut/api/wiki/Websocket-API) have no effect. If you need incremental updates, please use [Websocket APIs](https://github.com/coinut/api/wiki/Websocket-API) instead. 