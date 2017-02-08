# Config metatable

Provides access to the server `config.lua` file

* [config:get(index)](#get)

# get

Retrieves the given value from the `config.lua` file

```lua
local world = config:get("worldType")
--[[ world = pvp ]]--
```