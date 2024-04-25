Sample python to write CBOR output in global test for a lua file for reading in later with lua. Uses https://pypi.org/project/cbor2/
```py
import cbor2

f = open("test.lua", "w+b")
dumped = cbor2.dumps([1])

patterns = [
    [b'\\', b'\\\\'],
    [b'\0', b'\\000'],
    [b'\a', b'\\a'],
    [b'\n', b'\\n'],
    [b'\r', b'\\r'],
    [b'\"', b'\\\"'],
]

replaced = dumped

for swaps in patterns:
    replaced = dumped.replace(swaps[0], swaps[1])

f.write(bytes("test = \"", "utf-8") + replaced + bytes("\"",
    "utf-8"))
```

Same output, in test2.lua, but using lua:
```lua
LibCBOR = loadfile("../LibCBOR/LibCBOR.lua")()

f = io.open("test2.lua", "w+b")

dumped = LibCBOR:Serialize({1})

replaced = dumped:gsub("\\", "\\\\"):gsub("%z", "\\000"):gsub("\a", "\\a"):gsub("\n", "\\n"):gsub("\r", "\\r"):gsub("\"", "\\\"")

f:write("test = \"" .. replaced .. "\"")
```