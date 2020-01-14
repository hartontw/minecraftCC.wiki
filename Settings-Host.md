The purpose is offer a easy way to send info through modems in a general way.
```lua 
modemHost: {channel:number, replyChannel:number}
rednetHost: { [receiverID:number | hostname:string | nil], protocol:[string|bool] }
option: [modemHost|rednetHost]

settings.set("hosts", {string}:[{string}:option | option]
```
- **Hosts** are split in protocols, for each protocol can exist multiple hosts. If an empty string is provided as a key, all protocols will be sent to this entry.
- There are two options for sending messages to hosts; **modem or rednet**.
- For **modem** requests the parameters required are **channel, replyChannel**.
- For **rednet** the parameters will be different according if the transmission is a **request**, a **lookup** or a **broadcast**. **Protocol** can be specified as a new one, set as true for use the same as hosts key or false for not using any protocol.
- Protocols can output messages through all connected modems or filter by side and type. Valid filters are **side, wired and wireless**.

###### Examples
```lua
local hosts = settings.get("hosts", {})
-- all protocols
hosts[""] = {
    -- send messages through top modem at channel 1
    top={ channel=1, replyChannel=2 },
    -- send a ping lookup through all wireless connected modems
    wireless={ protocol="ping" }
}
settings.set("hosts", hosts)
```

```lua
local hosts = settings.get("hosts", {})
-- logs protocol
hosts["logs"] = {
    -- send messages through all wired connected modems at channel 10
    wired={ channel=10, replyChannel=6 },
    -- send messages using logs protocol through bottom modem to computer 16
    bottom={ receiverID=16, protocol=true }
}
settings.set("hosts", hosts)
```

```lua
local hosts = settings.get("hosts", {})
-- gps protocol
hosts["gps"] = {
    -- send a broadcast through wireless connected modems
    wireless={}
}
settings.set("hosts", hosts)
```

```lua
-- sets hosts with a new list with a single protocol (ping)
-- ping outputs through all connected modems at channel 24
settings.set("hosts", {ping = {channel=24, replyChannel=2}})
```