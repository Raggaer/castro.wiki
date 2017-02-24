# Metatable:time

Helper functions to work with time values

- [time:parseUnix(timestamp)](#parseUnix)

# parseUnix

Parses the given unix timestamp and returns a castro time table. This table contains the following fields

- Year
- Month
- Day
- Hour
- Minute
- Second
- Result

The result field is a time string with the following format `Mon Jan 2 15:04:05`

```lua
local parsed = time:parseUnix(1487974045)
--[[
parsed.Year = 2017
parsed.Month = 2
parsed.Day = 24
parsed.Hour = 23
parsed.Minute = 08
parsed.Second = 30
parsed.Result = Fri Feb 24 23:08:30
]]--
```
