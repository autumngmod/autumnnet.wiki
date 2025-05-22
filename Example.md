```lua
-- Shared
autumnnet.register("example", {
  server = {
    { "exampleData", "table" }
  },
  client = {
    { "user", "player" }
  }
})

if (SERVER) then
  -- SERVER
  local player = Player(1)
  
  if (not IsValid(player)) then
    return
  end

  autumnnet.send("example", player, {
    user = Player(2)
  })
else
  -- Client
  autumnnet.listen("example", function(package)
    print(package.user:Nick())
  end)
end
```