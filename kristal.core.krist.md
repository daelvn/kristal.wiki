# `kristal.core.krist`
This internal module (which you can actually import and use) provides functions for making requests to the Krist API.
## Creating a `Krist` object
The `Krist` class will have an endpoint, HTTP protocol string and Websocket protocol string properties, and HTTP request methods (along with `:socketConnect`).
```lua
local api = Krist:new ("krist.ceriat.net")
```
## Properties
### `api.endpoint`
The first argument passed to `:new`.
### `api.httpProtocol`
The HTTP protocol string and second argument to `:new`.
Defaults to "http://".
### `api.wsProtocol`
The Websocket protocol string and second argument to `:new`.
Defaults to "ws://".

## Methods
### `api:GET {at,ft}` -> `table response`
Performs a synchronous GET request to the API, `at` is the route ("/transactions/latest") and `ft` is a table that contains the replacements, so if your route is `/addresses/:address` and `ft` is `{address="khugepoopy"}`, it will become `/addresses/khugepoopy`.
### `api:POST {at,ft,params}` -> `table response`
Performs a synchronous POST request to the API, works similarly to `api:GET`, but the `params` table argument are the parameters for the request.
### `api:PUT {at,ft,params}` -> `table response`
Clone of `api:POST`, but it uses `X-HTTP-Method-Override` to simulate a `PUT` request.
### `api:DELETE {at,ft,params}` -> `table response`
Clone of `api:POST`, but it uses `X-HTTP-Method-Override` to simulate a `DELETE` request.
### `api:socketConnect`
Under no circumstance you should use this method, it is preferrable that you use the `socketConnect` function in `kristal.Transaction.Agent`, as it is an improved wrapper. 