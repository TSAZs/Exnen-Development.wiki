## Define 
```javascript
var x: "hi";
let y: "hi2";
const z: "hi3"; 
```

## Functions
```lua
func x[] (
   -- Code
)

async func x[] (
   expect functiongood[] -- await statement
)
```

## Terminal
```lua
-- simple log
write["Hello World!"];
input["fff"];
clear[];
-- terminal property
$.table[]; -- js table
$.print[]; -- print 
$.clear[]; -- clear cmd
$.prompt[]; -- input
$.run[]; -- run a cmd command
$.error[] -- tiny error
-- cmd variables
color.blue
color.red
color.yellow
color.magenta
color.green
color.Reset
color.gray
color.cyan
color.white
```

## IF
```javascript
var x: 13
if [x :: 13] (
   write[x::13];
)
```

## Cycles
```lua
while[x :: y] (
  -- Code
)

for [] ()
```

## Import
```lua
var modl: Import["modl"];
-- for js modules
```

## Return Statement
```javascript
if [x !:: y] (
   ret;
)
```

## Convert
```lua
-- Int
Int.Convert["3"]
Int.Stringify[3]
-- Json
Json.Parse["{}"]
Json.String.Convert[json]
```

## eval
```javascript
run("EXNEN_SCRIPT")
run("NODEJS_SCRIPT")
```

## Stop scripts
```javascript
exit[];
```

## Tags
```lua
#codespace () --Exnen Base Code
#apicloud () --Exnen Tsaz Api Maker
```
## System
```js
system.shutdown[];
system.reboot[];
system.mkdir["dirName"];
```

## System functions
```js
system.shutdown[];
system.reboot[];
system.mkdir["dirName"];
```

## Other functions
```lua
GET_BRACKET["[]"] -- get brackets name
fetch["https://url", (json: true/false) (auth: optional)]
release.error[(code £ code, text £ "text", description £ "desc")]
release.warn[(text £ "text", description £ "desc")]
esc[] -- \n
calc.math[calc] -- calculate a number (ex 1+1)
calc.random[num] -- generate a number

Json.String.__brackets__ -- returns "()"
encode["text", "base64"]
```

```exn
#codespace (
   write["ciao!"] --example
)
```