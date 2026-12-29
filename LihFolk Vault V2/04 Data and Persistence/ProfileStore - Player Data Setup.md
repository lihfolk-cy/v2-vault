---
tags: [data, datastore, session-locking, profiles, profilestore, type/guide, area/data, level/beginner]
---
# ProfileStore - Player Data Setup

<!-- tldr:start -->
> [!tldr] TL;DR
> - Avoid: No `EndSession` on `PlayerRemoving` (Rejoining takes long)
> - Avoid: Own autosave or `BindToClose` save on the same key (Fights the library)
> - Avoid: `Steal = true` for normal loading (Skips the lock: lost or duplicated data.)
> - nil from `StartSessionAsync` kicks.
> - `OnSessionEnd` drops the profile and kicks.
> - `EndSession` on leave, and when the player left during load.
>
> Cost: TL;DR ~140 tok · whole note ~1.1k tok. Read more: ## Setup · ## Numbers worth knowing · ## Common mistakes · ## Checklist
<!-- tldr:end -->

The short path to session-locked player data with loleris' ProfileStore. For why session locking matters, or to build your own, see [[Session Locking and Profile Libraries]].

Sources: ProfileStore docs, tutorial and source (github.com/MadStudioRoblox/ProfileStore), read on 2026-12-29. Check them for changes.

## Setup

1. Put the `ProfileStore` ModuleScript from the author's repository in `ServerScriptService`.
2. Add the Script below next to it.
3. Only the server touches `profile.Data`. Clients get copies through attributes or remotes.

```lua
--!strict
-- ServerScriptService/PlayerData (Script)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ServerScriptService = game:GetService("ServerScriptService")

local ProfileStore = require(ServerScriptService.ProfileStore)

local TEMPLATE = { Coins = 0, Items = {} }

local PlayerStore = ProfileStore.New("PlayerData_v1", TEMPLATE)
if RunService:IsStudio() then
	PlayerStore = PlayerStore.Mock -- forgotten when the test server stops
end

local profiles = {}

local function onPlayerAdded(player: Player)
	local profile = PlayerStore:StartSessionAsync(`{player.UserId}`, {
		Cancel = function()
			return player.Parent ~= Players
		end,
	})
	if not profile then
		player:Kick("Your data could not be loaded. Please rejoin.")
		return
	end

	profile:AddUserId(player.UserId) -- for data deletion requests
	profile:Reconcile() -- adds keys that are new in TEMPLATE

	profile.OnSessionEnd:Connect(function()
		profiles[player] = nil
		player:Kick("Your data was opened on another server. Please rejoin.")
	end)

	if player.Parent ~= Players then
		profile:EndSession() -- left while loading
		return
	end
	profiles[player] = profile
	player:SetAttribute("Coins", profile.Data.Coins)
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	task.spawn(onPlayerAdded, player)
end

Players.PlayerRemoving:Connect(function(player)
	local profile = profiles[player]
	if profile then
		profile:EndSession()
		profiles[player] = nil
	end
end)
```

Changing data is a normal table write, only while the profile is in `profiles`:

```lua
local profile = profiles[player]
if profile then
	profile.Data.Coins += 10
	player:SetAttribute("Coins", profile.Data.Coins)
end
```

## Numbers worth knowing

Defaults in the source, changeable with `ProfileStore.SetConstant`:

| Constant | Default | Meaning |
|---|---|---|
| `AUTO_SAVE_PERIOD` | 300 s | Auto-save interval. A server crash can lose up to this much |
| `START_SESSION_TIMEOUT` | 120 s | Load gives up. Passing `Cancel` turns this timeout off |
| `SESSION_STEAL` | 40 s | A conflict is resolved by taking the session |
| `ASSUME_DEAD` | 630 s | A session with no updates this long counts as crashed |

Call `profile:Save()` only when something must not be lost, such as a purchase ([[Purchase Data and Receipts]]). `Save` does not wait for the write; watch `profile.OnAfterSave` for confirmation.

## What may be stored

Only DataStore-safe values: no Instances, `Vector3`, `CFrame`, NaN, mixed tables, gaps in arrays or cycles. Store ids and numbers.

## Common mistakes

| Mistake | Symptom |
|---|---|
| No `EndSession` on `PlayerRemoving` | Rejoining takes long |
| Own autosave or `BindToClose` save on the same key | Fights the library |
| `Steal = true` for normal loading | Skips the lock: lost or duplicated data. Debugging only |
| Testing without `.Mock` with API access on | Test values end up in real saves |
| Expecting `Reconcile` to change types or rename keys | It only fills missing keys; write a migration ([[Data Schema Design and Migrations]]) |

## Checklist

- [ ] nil from `StartSessionAsync` kicks.
- [ ] `OnSessionEnd` drops the profile and kicks.
- [ ] `EndSession` on leave, and when the player left during load.
- [ ] `AddUserId` called.
- [ ] Studio uses `.Mock`.
- [ ] Tested in a published game: join, change data, rejoin.

## See also
[[Session Locking and Profile Libraries]] · [[ProfileStore]] · [[Data Schema Design and Migrations]] · [[Purchase Data and Receipts]] · [[DataStore Fundamentals]]
