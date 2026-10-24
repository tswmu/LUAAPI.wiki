# Reading config files (XML / INI / TXT / Lua)

## Paths

| Path | Relative to |
|---|---|
| `"Includes\\ABC\\abc.xml"` | The `Data\LuaAPI\` folder |
| `"..\\Data\\Event\\abc.xml"` | Starts with `..`: the GameServer folder |

If the file cannot be read, the function returns `nil` and an error message:

```lua
local cfg, err = File.ReadXml("Includes\\ABC\\abc.xml")
if cfg == nil then Log.AddC(1, err) return end
```

## XML

`File.ReadXml(path)` returns the root tag as:

```lua
root = {
    name = "TagName",                       -- tag name
    attr = { Attribute = "value" },         -- attributes
    kids = { --[[ child tags, same shape ]] },
    text = "text inside the tag",
}
```

Attribute values are always strings; use `tonumber()` when you need a number.

```xml
<Reward>
    <Item Index="6181" Level="15" Count="1"/>
</Reward>
```

```lua
local root = File.ReadXml("Includes\\ABC\\abc.xml")

for _, node in ipairs(root.kids) do
    if node.name == "Item" then
        local index = tonumber(node.attr.Index)
    end
end
```

## INI

`File.ReadIni(path)` returns `{ [Section] = { Key = "Value" } }`. Lines starting with `;` or `#` are comments. Keys outside any section go into `[""]`.

```ini
[Reward]
Rate = 2
```

```lua
local ini = File.ReadIni("Includes\\ABC\\abc.ini")
local rate = tonumber(ini["Reward"]["Rate"]) or 1
```

## TXT, Lua and file checks

| Function | Description |
|---|---|
| `File.ReadText(path)` | Table of lines: `{ "line 1", "line 2", ... }`. |
| `require("ABC\\Config")` | Loads a Lua file once. |
| `LoadScript("Includes\\ABC\\Config.lua")` | Runs a Lua file every time it is called. |
| `File.Exists(path)` | `true` / `false`. |

INI values can also be read and written one by one with `Config.ReadNumber`, `Config.ReadString` and `Config.SaveString` ([Function reference](LuaAPI-Functions#config-ini)).

---
Next: [Database](LuaAPI-Database)
