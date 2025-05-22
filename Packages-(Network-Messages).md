A packet is a ``net'' message received, processed by the **AutumnNet** ``net'' engine.

The packet is completely safe, meaning that it will contain all fields described in the schema.\
Packets that do not have a particular field will be ignored by **AutumnNet**.

## Sending
```lua
autumnnet.send("exampleMessage", Player(1), {
  banReason = "NonRP"
})
```
## Asynchronius sending with reply awaiting
```lua
local function send()
  local response = autumnnet.sendAsync("exampleMessage", Player(1), {
    banReason = "NonRP"
  })

  print(type(response)) -- table | string (if timeout)
end

local co = coroutine.create(send)
coroutine.resume(co)
```

This will send a message to the client, and wait for the client to send a reply.

### Replying
```lua
autumnnet.listen("exampleMessage", function(package)
  print(package:getSender(), package.banReason) -- NULL, "NonRP"

  return {
    admin = Player(2)
  }
end)
```

### Listening
> [!IMPORTANT]
> Callback in the ``listen`` function is placed in ``coroutine``, so you can write asynchronous code in it.

> [!IMPORTANT]
> If the callback returns something, ``AutumnNet`` counts it as a ``Message Reply''.

```lua
autumnnet.listen("exampleMessage", function(package)
  local co = coroutine.running()
  print(co) -- thread <address>
  print(package:getId(), package:getSender(), package:getPayload()) -- sha256 hashsum, Entity, table
  print(package.banReason)

  -- reply
  return {
    admin = package:getSender()
  }
end)
```