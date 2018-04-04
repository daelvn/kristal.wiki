# `kristal.Wallets` / `kristal.core.wallets`
This module only returns a function to format pkeys into wallets.
## Usage
```lua
local Wallet = require "kristal".Wallet
local sha256 = require "kristal".hash

local pkey   = "your-pkey"
local wpkey  = Wallet "kristwallet" (pkey, sha256)
```
## Accepted formats
### kristwallet
This is the most common format, used in most wallets, as well.
`sha256 ("KRISTWALLET" .. pkey) .. "-000"`
### kristwallet_username
An extension of the kristwallet format, it uses an username as well.
`sha256("KRISTWALLETEXTENSION" .. sha256(sha256(username) .. "^" .. sha256(pkey))) .. "-000"`
### jwalelset
Hashes the pkey with SHA256 18 times.
`sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(sha256(privatekey))))))))))))))))))`
### plain
Does not format the pkey.
### dvseal / dvseal-new
This format was thought to be used with Kristecon (bank framework) for account securing. It is the format itself that forces a secure password, while maintaining a password you can remember, and makes it hardly crackable.
If you don't have an account that uses dvseal yet, please use `dvseal-new` as the format. If you already have an hrnd, use the `dvseal` format and provide it, so that Kristal can generate the password that will access your account. Ideally, a wallet program will store your hrnd so that you only have to enter it once, then you enter your password normally.
#### dvseal
`sha256 ("DVSEAL:" .. sha256 (pkey) .. ";" .. hrnd) .. "-000"`
#### hrnd (generation in dvseal-new)
```lua
local rnd16 = ""
for i=1,16 do
  math.randomseed (os.epoch "utc")
  rnd16 = rnd16 .. tostring (math.random(0,9)
end
local hrnd = ("%x"):format (tonumber(rnd16))
```