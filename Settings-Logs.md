The purpose is offer an easy way to save and send logs in same computer and attached peripherals.
##### Levels:
0. debug (lightGray)
1. info (white)
2. alert (orange)
3. error (red)
#

```lua
write: { format:[string|nil], path:[string|nil], split:bool }
peripheral: { filter:[{number}:string|string|nil], format:[string|nil], [path:[string|nil], split:bool | nil], call:[string|nil] }

settings.set("logs", 
    {number}: { 
        print: [ string | bool | nil ],
        save: [ write | string | bool ],
        send: [ string | bool ],
        peripherals: [ {string}:[peripheral|string] | peripheral | string | nil ]
}
```

- If **logs** are not set, logs will be printed only in same computer at info level without format.
- Each log level can be configured. The last index found will be copy to all levels above.
- **Format** accepts regular expressions. See tables below.
- **Print** is used to define how to print in the same computer logs messages. If nil, prints level 1 (inclusive) to above without format. To disable set to false.
- **Save** is used to write logs in files. If **path** is not set, logs will be written in **"logs"** directory. If **split** is set, folders and files will be created for every program or api.
- **Send** is used to send logs through "logs" protocol that can be set at settings hosts.
- **Peripherals** can by filtered by type.
- **Monitors, printers, drives, etc** can be identified by side, name (regex is valid) or function expression. If side is not matching peripheral but a modem is attached, search all matching peripherals in this side.
- **Peripherals**, when not filtered, can be identified by side and name. If side is modem, search all peripherals in this side. If filter is nil, logs will be send to all peripherals. The field **call** is used to send a call function with message as parameter for all peripherals not implemented.

If message is not found, will be add at the end.

| Format        | Output        |
| ------------- |:-------------:|
%l | level number
%L | level name
%@ | message

###### Minecraft day and time
| Format        | Output        |
| ------------- |:-------------:|
%mc_d | day
%mc_D | day and time
%mc_h | hour 24
%mc_i | hour 12
%mc_m | minute
%mc_p | "am" or "pm"
%mc_r | 12h clock
%mc_R | 24h clock
%mc_s | second
%mc_t | time
%mc_T | formated time

###### Computer info
| Format        | Output        |
| ------------- |:-------------:|
%cc_c | internal clock
%cc_I | computer ID
%cc_L | computer label
%cc_p | position short
%cc_P | position long
%cc_r | rotation
%cc_R | cardinal
%cc_V | os version
%cc_x | x position
%cc_y | y position
%cc_z | z position

###### Debug info
| Info        | Output        |
| ------------- |:-------------:|
%!f | file name
%!l | current line
%!n | program name
%!v | program version
%!t | traceback

###### [Date](https://github.com/hartontw/minecraftCC/wiki/Date-format)
| Format        | Output        |
| ------------- |:-------------:|
... | ...

###### Examples
```lua
-- prints in same computer from info level to above without header
settings.set("logs", nil)
```

```lua
-- prints in same computer from debug level to above without header
settings.set("logs", { [0]={} } )
```

```lua
-- prints in same computer from alert level to above with time as header
settings.set("logs", { [2]={
    print="[%X]"
}})
```

```lua
-- prints in same computer from info level to error without header
-- prints in error level with program name and line
settings.set("logs", { [1]={} , [3]={print:"%!n:%!l:"} })
```

```lua
-- prints in same computer from debug level to above with minecraft as header
-- saves in same computer from debug level to above in "info/logs" with computer position as header
settings.set("logs", { [0]={
        print="%mc_R: ",
        save={format="[%cc_p]", path="info/logs"}
    }
})
```

```lua
-- not printing in same computer
-- shows in all connected printers with level log number as header
settings.set("logs", {[0]={
        print= false,
        peripherals= {printer="%l: "}
    }
})
```

```lua
-- prints in same computer from info level to above without header
-- shows in all connected advanced monitors with computer ID as header
settings.set("logs", {[0]={
        peripherals= { monitor= {filter="(name, object) return object.isColor()", format="%cc_I: "} }
    }
})
```

```lua
-- prints in same computer from info level to above without header
-- sends logs to all connected peripherals at top and to drive_1 with message new line an debug traceback 
settings.set("logs", {[3]={
        peripherals= { filter={"top", "drive_1"}, format="%@%n%!t"}
    }
})
```