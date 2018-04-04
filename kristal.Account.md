# `kristal.Account`
## Importing `kristal.Account`
Locate the `kristal` folder in your system. It should usually be in your working directory or `/lib/kristal`.
```lua
local Kristal = require "kristal"
```
## `object Account`
### Creating a new `Account`
The constructor accepts a set of parameters of which most are optional except for `address`. There are parameters that depend on others. Below is a list of the most common groups of parameters.
#### Account information
- `{ address = "khugepoopy" }`
- `{ name    = "dv.kst" }`
#### Authenticated account
- `{ address = "khugepoopy", own = true, key = "wallet-private-key" }`
- `{ name = "dv.kst", own = true, key = "wallet-private-key" }`
> Note: Often, accounts are protected by a wallet hashing function. You can generate your wallet private key with Kristal.Wallet "type" (key, sha256_function).
```lua
local khugepoopy = Kristal.Account:new {address="khugepoopy"}
```
### Properties
```lua
Account {
  string address*,    -- Address that the account uses
  string name,        -- Name, if the account has provided it
  string key,         -- The private key of the account
  string hrnd,        -- hrnd for the Dvseal wallet format
  info {
    number balance,   -- Current balance of the account
    number totalIn,   -- Total money that has gone in the account
    number totalOut,  -- Total money that has gone out of the account
    string firstSeen, -- Date on which the user was first seen (first transaction)
    transactions {
      number total,   -- Total number of transactions
      table latest    -- A table that contains the latest 10 transactions
    },
    names {
      number total,   -- Total number of registered names
      table list      -- List of registered names
    }
  }
}
```
### Methods
#### `account:update ()`
Updates the `info` field in the account properties.
