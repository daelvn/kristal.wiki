# `kristal.Transaction`
This module provides the necessary classes to handle and make transactions, as well as sorting functions.
## `class TransactionHandler`
This class provides an easy way to trigger callbacks on transactions.
### Methods
#### `TransactionAgent:new ()` -> `object handler`
The constructor takes no arguments
#### `handler:on (Address address, function trigger)`
Adds a trigger, so that when a transaction is done to that address, the trigger is executed. The trigger function must take two arguments: `Transaction` and `Metadata`.
## `class TransactionAgent`
This class provides the methods to act on transactions, handling or making.
### Properties
```lua
TransactionAgent {
  involved {
    table ingoing,
    table outgoing
  }
}
```
`involved` represents all the transactions that the library has been involved in, classified in `ingoing` (handled) and `outgoing` (made). They are sorted by order of processing.
### Methods
#### `TransactionAgent:new ()` -> `object agent`
The constructor does not take any argument.
#### `agent.serializeMetadata (table metadata)` -> `string metadata`
#### `agent.serialiseMetadata (table metadata)` -> `string metadata`
The only argument is the table which is to be converted to a metadata string. `metadata["$"]` is used as the name of the transaction, if specified.
#### `agent.parseMetadata (string metadata)` -> `table metadata`
Returns a table with the parsed metadata. There are special fields, such as `metadata["$"]` for the full name (`a@name.kst`, `dv.kst`), `metadata._name` for only the name and `metadata._meta` for only the metaname.
#### `agent:make (Account From, Account To, number amount, table metadata)`
Performs a transaction to another account.
```lua
local from = Account:new {name="dv.kst", own=true, key="pkey", format="dvseal"}
local to   = Account:new {address="khugepoopy"}

agent:make (from, to, 100)
```
#### `agent:wrap (ws_data data, function handler)` -> `function() handler(...) end`
This wraps a handler to get easier data and store the transaction.
#### `agent:socketConnect (Account own, function agent:wrap, Table* handler)`
> Note: The table must be a TransactionHandler, as it includes a `__call` metamethod.
Connects to the Krist API Websocket and starts the transaction handling. *Should* be asynchronous.
#### `agent:sort (string on, string filter, string by, string inner_by)` -> `table sorted`
Lets you sort any of the involved transactions tables. `filter` and `by` accept `from-address`, `to-address`, `id` and `amount` as values. `inner_by` only supports `id` and `address`.
This function lets you do things such as: Finding the most valuable transaction that `kqvhol7m5v` has done to `khugepoopy.
```lua
local sorted = agent:sort ("outgoing", "from-address", "to-address", "amount")
local mostValuableTransaction = sorted.kqvhol7m5v.khugepoopy [1]
```
### Examples
#### Send KST to `khugepoopy` every time a transaction is done to `donate-to-lem@dv.kst`
```lua
local Kristal = require "kristal"

-- Accounts
local khugepoopy = Kristal.Account:new {address="khugepoopy"}
local dv_kst     = Kristal.Account:new {name="dv.kst", own=true, key="pkey", format="dvseal"}

-- Agent
local agent = Kristal.Transaction.Agent:new ()

-- Handler
local handler = Kristal.Transaction.Handler:new ()
handler:on ("donate-to-lem@dv.kst", function(Transaction,Metadata)
  agent:make (dv_kst, khugepoopy, Transaction.value, {donate="true",message="Someone donated through dv.kst"})
end)

-- Start listening to the Websocket
agent:socketConnect (dv_kst, agent:wrap, handler)

-- Tell Kristal to start executing
Kristal.go ()
```