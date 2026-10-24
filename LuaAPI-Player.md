# Player functions

`aIndex` is the index of a character in game. Read functions return `0` / `""` / `nil` for a character that is not in game; write functions return `false` and do nothing.

Write functions (everything that changes the character) need the character to be fully in game: they do nothing during `onPlayerLogout` either. A write function called with a missing or non-number value does nothing (for example `Player.SetMoney(aIndex, nil)` does not clear the Zen).

## Identity and account

### Player.IsOnline

`Player.IsOnline(aIndex)` → `boolean`

`true` if `aIndex` is a character that is in game. Any other index (monster, NPC, empty slot, character still at character select) gives `false`.

```lua
if Player.IsOnline(aIndex) then
    Message.Send(aIndex, 1, "Welcome back!")
end
```

### Player.IsOffline

`Player.IsOffline(aIndex)` → `boolean`

`true` if the character is in offline mode (off-attack / off-store): it stays in game but nobody is playing it.

```lua
if not Player.IsOffline(aIndex) then
    Message.Send(aIndex, 0, "Event starts in 5 minutes!")
end
```

### Player.GetName

`Player.GetName(aIndex)` → `string`

Character name. `""` if the character is not logged in.

```lua
local name = Player.GetName(aIndex)
Message.SendAll(0, name .. " has entered the game")
```

### Player.GetAccount

`Player.GetAccount(aIndex)` → `string`

Account name (login) of the character.

```lua
local account = Player.GetAccount(aIndex)
Log.Add("Login: " .. account .. " / " .. Player.GetName(aIndex))
```

### Player.GetAccountID

`Player.GetAccountID(aIndex)` → `number`

Account ID number in the database. Use it in SQL queries instead of the account name.

```lua
local accountId = Player.GetAccountID(aIndex)
DB.Execute("UPDATE my_rewards SET claimed = 1 WHERE account_id = " .. accountId)
```

### Player.GetCharacterID

`Player.GetCharacterID(aIndex)` → `number`

Character ID number in the database.

```lua
local charId = Player.GetCharacterID(aIndex)
DB.Execute("INSERT INTO my_log (char_id, action) VALUES (" .. charId .. ", 'login')")
```

### Player.GetIndexByName

`Player.GetIndexByName(name)` → `number`

`aIndex` of the in-game character with this name (upper / lower case does not matter). `-1` if no character with this name is in game on this GameServer.

```lua
local target = Player.GetIndexByName("Hero")
if target ~= -1 then
    Message.Send(target, 1, Player.GetName(aIndex) .. " is looking for you")
end
```

### Player.GetClass

`Player.GetClass(aIndex)` → `number`

Character class, one of the `CLASS_*` constants (`CLASS_DW`, `CLASS_DK`, `CLASS_FE` ...). It does not change with evolutions: use `Player.GetEvolution` for that.

```lua
if Player.GetClass(aIndex) == CLASS_DK then
    Message.Send(aIndex, 1, "Dark Knights get a bonus today")
end
```

### Player.GetDBClass

`Player.GetDBClass(aIndex)` → `number`

Class value stored in the database. It contains the class and the evolution together.

```lua
local dbClass = Player.GetDBClass(aIndex)
Log.Add(Player.GetName(aIndex) .. " db class " .. dbClass)
```

### Player.GetEvolution

`Player.GetEvolution(aIndex)` → `number`

Number of class evolutions done, from 0 (none) to 3.

```lua
if Player.GetEvolution(aIndex) < 2 then
    Message.Send(aIndex, 3, "You need your second class change to enter")
end
```

### Player.GetVIP

`Player.GetVIP(aIndex)` → `number`

VIP level of the account. `-1` means no VIP.

```lua
if Player.GetVIP(aIndex) > 0 then
    Message.Send(aIndex, 1, "VIP level " .. Player.GetVIP(aIndex))
end
```

### Player.GetVIPExpire

`Player.GetVIPExpire(aIndex)` → `number`

Time when the VIP ends, as a Unix timestamp (seconds, same unit as `os.time()`).

```lua
local left = Player.GetVIPExpire(aIndex) - os.time()
if left > 0 then
    Message.Send(aIndex, 1, "VIP ends in " .. math.floor(left / 86400) .. " days")
end
```

### Player.GetAuthority

`Player.GetAuthority(aIndex)` → `number`

Authority value of the character (the value that marks normal players and GMs).

```lua
local authority = Player.GetAuthority(aIndex)
Log.Add(Player.GetName(aIndex) .. " authority " .. authority)
```

### Player.IsGameMaster

`Player.IsGameMaster(aIndex)` → `boolean`

`true` for a GM character whose GM rights are switched on (`.auth`). A GM with rights switched off gives `false`.

```lua
if not Player.IsGameMaster(aIndex) then
    Message.Send(aIndex, 3, "This command is for GMs only")
end
```

### Player.HasAdminFlag

`Player.HasAdminFlag(aIndex, flag)` → `boolean`

`true` if the character is a GM and has the admin right `flag`. `flag` is a bit value from the server GM rights list (for example 64 = mute, 512 = ban). `false` for normal players and for `flag` 0.

```lua
local FLAG_MUTE = 64
if Player.HasAdminFlag(aIndex, FLAG_MUTE) then
    Message.Send(aIndex, 1, "You may mute players")
end
```

### Player.GetCodePage

`Player.GetCodePage(aIndex)` → `number`

Code page of the player's client, which tells the client language.

```lua
local codePage = Player.GetCodePage(aIndex)
Log.Add(Player.GetName(aIndex) .. " code page " .. codePage)
```

### Player.GetIP

`Player.GetIP(aIndex)` → `string`

IP address of the player.

```lua
Log.Add(Player.GetName(aIndex) .. " connected from " .. Player.GetIP(aIndex))
```

### Player.GetMac

`Player.GetMac(aIndex)` → `string`

MAC address sent by the player's client.

```lua
local mac = Player.GetMac(aIndex)
Log.Add(Player.GetAccount(aIndex) .. " MAC " .. mac)
```

### Player.GetDiskSerial

`Player.GetDiskSerial(aIndex)` → `number`

Serial number of the player's disk, as a number.

```lua
local serial = Player.GetDiskSerial(aIndex)
Log.Add(Player.GetAccount(aIndex) .. " disk " .. serial)
```

### Player.GetHardwareId

`Player.GetHardwareId(aIndex)` → `string`

Machine ID: MAC address and disk serial (8 hex digits) joined by `-`. Useful to limit characters per computer.

```lua
local hwid = Player.GetHardwareId(aIndex)
DB.Execute("INSERT INTO my_hwid (hwid) VALUES ('" .. DB.Escape(hwid) .. "')")
```

## Levels and experience

### Player.GetLevel

`Player.GetLevel(aIndex)` → `number`

Normal level of the character.

```lua
local level = Player.GetLevel(aIndex)
Message.Send(aIndex, 1, "Your level is " .. level)
```

### Player.GetMasterLevel

`Player.GetMasterLevel(aIndex)` → `number`

Master level of the character (0 if not a master yet).

```lua
local master = Player.GetMasterLevel(aIndex)
Message.Send(aIndex, 1, "Master level " .. master)
```

### Player.GetMajesticLevel

`Player.GetMajesticLevel(aIndex)` → `number`

Majestic level of the character.

```lua
if Player.GetMajesticLevel(aIndex) >= 100 then
    Message.Send(aIndex, 1, "You can enter the Majestic zone")
end
```

### Player.GetTotalLevel

`Player.GetTotalLevel(aIndex)` → `number`

Normal + Master + Majestic level.

```lua
if Player.GetTotalLevel(aIndex) < 400 then
    Message.Send(aIndex, 3, "You need total level 400")
end
```

### Player.GetLevelUpPoint

`Player.GetLevelUpPoint(aIndex)` → `number`

Unspent stat points (normal level).

```lua
local points = Player.GetLevelUpPoint(aIndex)
Message.Send(aIndex, 1, "You have " .. points .. " free points")
```

### Player.GetMasterPoint

`Player.GetMasterPoint(aIndex)` → `number`

Unspent Master skill tree points.

```lua
local points = Player.GetMasterPoint(aIndex)
Message.Send(aIndex, 1, "Free Master points: " .. points)
```

### Player.GetMajesticPoint

`Player.GetMajesticPoint(aIndex)` → `number`

Unspent Majestic skill tree points.

```lua
local points = Player.GetMajesticPoint(aIndex)
Message.Send(aIndex, 1, "Free Majestic points: " .. points)
```

### Player.GetUsedMasterPoints

`Player.GetUsedMasterPoints(aIndex)` → `number`

Points spent in the Master skill tree (sum of the levels of all Master skills).

```lua
local used = Player.GetUsedMasterPoints(aIndex)
local free = Player.GetMasterPoint(aIndex)
Message.Send(aIndex, 1, "Master points: " .. used .. " used, " .. free .. " free")
```

### Player.GetExperience

`Player.GetExperience(aIndex, levelType)` → `number`

Current experience. `levelType`: 0 normal (default), 1 master, 2 majestic. Another value returns 0.

```lua
local exp = Player.GetExperience(aIndex, 0)
Message.Send(aIndex, 1, "Experience: " .. exp)
```

### Player.GetNextExperience

`Player.GetNextExperience(aIndex, levelType)` → `number`

Experience needed for the next level. `levelType`: 0 normal (default), 1 master, 2 majestic.

```lua
local need = Player.GetNextExperience(aIndex, 1) - Player.GetExperience(aIndex, 1)
Message.Send(aIndex, 1, "Master exp left: " .. need)
```

### Player.GetLastGainedExp

`Player.GetLastGainedExp(aIndex)` → `number`

Amount of the last experience the character received.

```lua
local exp = Player.GetLastGainedExp(aIndex)
Message.Send(aIndex, 1, "Last experience gained: " .. exp)
```

### Player.GetReset

`Player.GetReset(aIndex)` → `number`

Reset count of the character.

```lua
local resets = Player.GetReset(aIndex)
Message.Send(aIndex, 1, "You have " .. resets .. " resets")
```

## Stats

`stat` values: `STAT_STRENGTH` 0, `STAT_AGILITY` 1, `STAT_VITALITY` 2, `STAT_ENERGY` 3, `STAT_LEADERSHIP` 4. Another value returns 0.

HP / MP / SD / AG and combat stats: `Object.GetPower`, `Object.GetCombatStat` ([Function reference](LuaAPI-Functions#hp-mp-sd-ag)).

### Player.GetStat

`Player.GetStat(aIndex, stat)` → `number`

Base stat (the points the character has put in).

```lua
local str = Player.GetStat(aIndex, STAT_STRENGTH)
Message.Send(aIndex, 1, "Base strength: " .. str)
```

### Player.GetAddStat

`Player.GetAddStat(aIndex, stat)` → `number`

Stat added by items, buffs and other bonuses. The value comes from the last stat calculation.

```lua
local bonus = Player.GetAddStat(aIndex, STAT_ENERGY)
Message.Send(aIndex, 1, "Energy from items and buffs: " .. bonus)
```

### Player.GetTotalStat

`Player.GetTotalStat(aIndex, stat)` → `number`

Base stat + added stat.

```lua
if Player.GetTotalStat(aIndex, STAT_AGILITY) < 1000 then
    Message.Send(aIndex, 3, "You need 1000 agility")
end
```

### Player.GetDefaultStat

`Player.GetDefaultStat(aIndex, stat)` → `number`

Starting value of the stat for the character's class.

```lua
local start = Player.GetDefaultStat(aIndex, STAT_VITALITY)
local added = Player.GetStat(aIndex, STAT_VITALITY) - start
Message.Send(aIndex, 1, "Vitality added since creation: " .. added)
```

## Money and PK

### Player.GetMoney

`Player.GetMoney(aIndex)` → `number`

Zen in the inventory.

```lua
if Player.GetMoney(aIndex) < 1000000 then
    Message.Send(aIndex, 3, "You need 1,000,000 Zen")
end
```

### Player.GetRuud

`Player.GetRuud(aIndex)` → `number`

Ruud of the character.

```lua
local ruud = Player.GetRuud(aIndex)
Message.Send(aIndex, 1, "Ruud: " .. ruud)
```

### Player.GetTradeZen

`Player.GetTradeZen(aIndex)` → `number`

Zen the character has placed in the open trade window, 0 if no trade is open.

```lua
local zen = Player.GetTradeZen(aIndex)
Log.Add(Player.GetName(aIndex) .. " offers " .. zen .. " Zen in trade")
```

### Player.GetPKCount

`Player.GetPKCount(aIndex)` → `number`

Kill count used for the PK status.

```lua
local kills = Player.GetPKCount(aIndex)
Message.Send(aIndex, 1, "PK count: " .. kills)
```

### Player.GetPKLevel

`Player.GetPKLevel(aIndex)` → `number`

PK level, 0..6: 3 is normal, values above 3 are murderer levels (6 = murderer level 3), values below 3 are hero levels.

```lua
if Player.GetPKLevel(aIndex) > 3 then
    Message.Send(aIndex, 3, "Murderers cannot use this NPC")
end
```

### Player.GetPKTimer

`Player.GetPKTimer(aIndex)` → `number`

PK points left: how much the character still has to "pay" before the PK status ends. The server checks it, not the client. The points do **not** go down with time: every monster the character kills takes away points equal to the monster level. When they reach 0 the character is a commoner again.

The points also set the PK level: above 43200 = murderer level 3 (hero for heroes), above 21600 = level 2, above 0 = level 1. A kill sets them to 21600 (1st), 43200 (2nd) or 86400 + 3600 per extra kill (3rd and more), up to the server's murder limit. The `/pkpoints` chat command shows the same value to the player.

```lua
local points = Player.GetPKTimer(aIndex)
if points > 0 then
    Message.Send(aIndex, 1, "Kill monsters worth " .. points .. " levels to clear your PK status")
end
```

### Player.GetPKTotalCount

`Player.GetPKTotalCount(aIndex)` → `number`

Total number of players this character has killed (statistics, does not go down).

```lua
local total = Player.GetPKTotalCount(aIndex)
Message.Send(aIndex, 1, "Players killed in total: " .. total)
```

### Player.GetMuteTime

`Player.GetMuteTime(aIndex)` → `number`

Seconds of chat ban left, 0 if the character is not muted.

```lua
local left = Player.GetMuteTime(aIndex)
if left > 0 then
    Message.Send(aIndex, 3, "You are muted for " .. left .. " seconds")
end
```

## Guild, party, gens

### Player.GetPartyNumber

`Player.GetPartyNumber(aIndex)` → `number`

Party number, `-1` if the character is not in a party. Use it with the `Party` functions.

```lua
local party = Player.GetPartyNumber(aIndex)
if party ~= -1 then
    Message.Send(aIndex, 1, "Party members: " .. Party.GetCount(party))
end
```

### Player.GetGuildNumber

`Player.GetGuildNumber(aIndex)` → `number`

Guild number, 0 if the character has no guild.

```lua
if Player.GetGuildNumber(aIndex) == 0 then
    Message.Send(aIndex, 3, "You must be in a guild")
end
```

### Player.GetGuildName

`Player.GetGuildName(aIndex)` → `string`

Guild name, `""` if the character has no guild.

```lua
local guild = Player.GetGuildName(aIndex)
if guild ~= "" then
    Message.Send(aIndex, 2, "Welcome, member of " .. guild)
end
```

### Player.GetGuildStatus

`Player.GetGuildStatus(aIndex)` → `number`

Rank in the guild: 128 guild master, 64 assistant, 32 battle master, 0 member, `-1` no guild.

```lua
if Player.GetGuildStatus(aIndex) == 128 then
    Message.Send(aIndex, 1, "Only guild masters can register")
end
```

### Player.GetGuildUnionNumber

`Player.GetGuildUnionNumber(aIndex)` → `number`

Alliance number of the character's guild, 0 if no guild or no alliance.

```lua
if Player.GetGuildUnionNumber(aIndex) ~= 0 then
    Message.Send(aIndex, 1, "Your guild is in an alliance")
end
```

### Player.GetGuildUnionName

`Player.GetGuildUnionName(aIndex)` → `string`

Name of the alliance (the alliance master guild), `""` if none.

```lua
local union = Player.GetGuildUnionName(aIndex)
if union ~= "" then
    Message.Send(aIndex, 2, "Alliance: " .. union)
end
```

### Player.GetGuildRelationship

`Player.GetGuildRelationship(aIndex, bIndex)` → `number`

Guild relationship between two characters: 0 none, 1 alliance, 2 rival, 4 alliance master, 8 rival master. 0 if one of them has no guild or is not logged in.

```lua
local target = Object.GetTarget(aIndex)
if target ~= -1 and Player.GetGuildRelationship(aIndex, target) == 2 then
    Message.Send(aIndex, 3, "This is a rival guild member")
end
```

### Player.GetGensFamily

`Player.GetGensFamily(aIndex)` → `number`

Gens family: 0 none, 1 Duprian, 2 Vanert.

```lua
local family = Player.GetGensFamily(aIndex)
if family == 0 then
    Message.Send(aIndex, 3, "Join a Gens first")
end
```

### Player.GetGensRank

`Player.GetGensRank(aIndex)` → `number`

Gens ranking position.

```lua
local rank = Player.GetGensRank(aIndex)
Message.Send(aIndex, 1, "Gens ranking: " .. rank)
```

### Player.GetGensSymbol

`Player.GetGensSymbol(aIndex)` → `number`

Gens symbol level (the badge level).

```lua
local symbol = Player.GetGensSymbol(aIndex)
Message.Send(aIndex, 1, "Gens symbol level: " .. symbol)
```

### Player.GetGensContribution

`Player.GetGensContribution(aIndex)` → `number`

Gens contribution points.

```lua
local points = Player.GetGensContribution(aIndex)
Message.Send(aIndex, 1, "Gens contribution: " .. points)
```

### Player.GetCastleSiegeSide

`Player.GetCastleSiegeSide(aIndex)` → `number`

Castle Siege side: 0 none, 1 defense, 2 or more attack sides.

```lua
if Player.GetCastleSiegeSide(aIndex) == 1 then
    Message.Send(aIndex, 1, "You defend the castle")
end
```

## Other character state

### Player.GetQuestState

`Player.GetQuestState(aIndex, quest)` → `number`

State of a class-change quest: 0 not started, 1 accepted, 2 complete, 3 cleared, 255 when the quest does not exist or the character has no data for it.

```lua
if Player.GetQuestState(aIndex, 0) == 3 then
    Message.Send(aIndex, 1, "First class quest is done")
end
```

### Player.GetSkin

`Player.GetSkin(aIndex)` → `number`

Transformation (monster class the character looks like), `-1` if none.

```lua
if Player.GetSkin(aIndex) ~= -1 then
    Message.Send(aIndex, 3, "Remove your transformation first")
end
```

### Player.GetInterface

`Player.GetInterface(aIndex)` → `string`

Name of the window the character has open, `"interface_none"` if no window is open (for example `"interface_shop"`, `"interface_warehouse"`, `"interface_chaos_machine"`).

```lua
if Player.GetInterface(aIndex) ~= "interface_none" then
    Message.Send(aIndex, 3, "Close the open window first")
end
```

### Player.GetAccumulatedDamage

`Player.GetAccumulatedDamage(aIndex)` → `number`

Damage counter the server uses to wear down weapon durability. It goes back to 0 each time it passes 100.

```lua
local dmg = Player.GetAccumulatedDamage(aIndex)
Log.Add(Player.GetName(aIndex) .. " accumulated damage " .. dmg)
```

### Player.GetDeathLocation

`Player.GetDeathLocation(aIndex)` → `map, x, y` or `nil`

Place of the last death in this login session: 3 numbers. `nil` if the character has not died since login.

```lua
local map, x, y = Player.GetDeathLocation(aIndex)
if map then
    Message.Send(aIndex, 1, "You died in " .. Map.GetName(map) .. " " .. x .. "," .. y)
end
```

### Player.GetItem

`Player.GetItem(aIndex, slot)` → `table` or `nil`

Item in an inventory slot (equipment slots included), as an item table ([Item functions](LuaAPI-Items#item-table)). `nil` if the slot is empty or out of range.

```lua
local item = Player.GetItem(aIndex, 0)
if item then
    Message.Send(aIndex, 1, "Weapon: " .. Item.GetName(item.Index) .. " +" .. item.Level)
end
```

### Player.IsActionBlocked

`Player.IsActionBlocked(aIndex, action)` → `boolean`

`true` if the action is blocked by `Player.BlockAction`. `action` is an `ACTION_*` value (see [Player.BlockAction](#playerblockaction)).

```lua
if Player.IsActionBlocked(aIndex, ACTION_TRADE) then
    Message.Send(aIndex, 3, "Trading is blocked during the event")
end
```

## Write

Write functions return `true` when the value was changed and `false` when nothing was done (character not in game, value missing or not a number). Values out of range are clamped to the allowed range.

### Player.SetLevel

`Player.SetLevel(aIndex, level)` → `boolean`

Sets the normal level (1 to the server maximum). Experience goes to 0 of the new level. The client is not updated: call `Player.SendLevelUp` or `Player.SendInfo`.

```lua
if Player.SetLevel(aIndex, 400) then
    Player.SendInfo(aIndex)
end
```

### Player.SetMasterLevel

`Player.SetMasterLevel(aIndex, level)` → `boolean`

Sets the Master level (0 to the server maximum). Master experience goes to 0 and the Master status is sent to the client.

```lua
Player.SetMasterLevel(aIndex, 200)
Player.SendLevels(aIndex)
```

### Player.SetMajesticLevel

`Player.SetMajesticLevel(aIndex, level)` → `boolean`

Sets the Majestic level (0 to the server maximum). Majestic experience goes to 0 and the Majestic points are sent to the client.

```lua
Player.SetMajesticLevel(aIndex, 50)
Player.SendLevels(aIndex)
```

### Player.SetLevelUpPoint

`Player.SetLevelUpPoint(aIndex, points)` → `boolean`

Sets the unspent stat points. The client is not updated: call `Player.SendLevelUp` or `Player.SendInfo`.

```lua
Player.SetLevelUpPoint(aIndex, Player.GetLevelUpPoint(aIndex) + 500)
Player.SendLevelUp(aIndex)
```

### Player.SetMasterPoint

`Player.SetMasterPoint(aIndex, points)` → `boolean`

Sets the unspent Master points and updates the client.

```lua
Player.SetMasterPoint(aIndex, Player.GetMasterPoint(aIndex) + 10)
Message.Send(aIndex, 1, "You received 10 Master points")
```

### Player.SetMajesticPoint

`Player.SetMajesticPoint(aIndex, points)` → `boolean`

Sets the unspent Majestic points and updates the client.

```lua
Player.SetMajesticPoint(aIndex, Player.GetMajesticPoint(aIndex) + 5)
Message.Send(aIndex, 1, "You received 5 Majestic points")
```

### Player.SetStat

`Player.SetStat(aIndex, stat, value)` → `boolean`

Sets a base stat (`STAT_*`). Only the data changes: call `Player.ReCalc` or `Player.SendInfo` to apply it and update the client.

```lua
Player.SetStat(aIndex, STAT_STRENGTH, 1000)
Player.SetStat(aIndex, STAT_AGILITY, 1000)
Player.SendInfo(aIndex)
```

### Player.SetMoney

`Player.SetMoney(aIndex, zen)` → `boolean`

Sets the Zen and updates the client. Capped at the server Zen limit.

```lua
local price = 5000000
if Player.GetMoney(aIndex) >= price then
    Player.SetMoney(aIndex, Player.GetMoney(aIndex) - price)
end
```

### Player.SetRuud

`Player.SetRuud(aIndex, ruud)` → `boolean`

Sets the Ruud and updates the client.

```lua
Player.SetRuud(aIndex, 0)
Message.Send(aIndex, 1, "Your Ruud has been reset")
```

### Player.AddRuud

`Player.AddRuud(aIndex, amount)` → `boolean`

Adds Ruud; a negative amount takes Ruud. Returns `false` and takes nothing if there is not enough. Updates the client.

```lua
if Player.AddRuud(aIndex, -1000) then
    Message.Send(aIndex, 1, "1000 Ruud taken")
else
    Message.Send(aIndex, 3, "Not enough Ruud")
end
```

### Player.SetReset

`Player.SetReset(aIndex, resets)` → `boolean`

Sets the reset count. The client is not updated: call `Player.SendInfo`.

```lua
Player.SetReset(aIndex, Player.GetReset(aIndex) + 1)
Player.SetLevel(aIndex, 1)
Player.SendInfo(aIndex)
```

### Player.SetPKCount

`Player.SetPKCount(aIndex, count)` → `boolean`

Sets the PK kill count.

```lua
Player.SetPKCount(aIndex, 0)
Message.Send(aIndex, 1, "Your PK count was cleared")
```

### Player.SetPKLevel

`Player.SetPKLevel(aIndex, level)` → `boolean`

Sets the PK level, 0..6 (3 = normal, 6 = murderer level 3), and updates the name colour.

```lua
if Player.GetPKLevel(aIndex) > 3 then
    Player.SetPKLevel(aIndex, 3)
    Player.SetPKTimer(aIndex, 0)
end
```

### Player.SetPKTimer

`Player.SetPKTimer(aIndex, points)` → `boolean`

Sets the PK points left (see `Player.GetPKTimer`). Only the points change: the PK level (name colour) is recalculated at the next monster kill. To clear the PK status at once, also set the PK count and PK level.

```lua
-- Clear the PK status now
Player.SetPKTimer(aIndex, 0)
Player.SetPKCount(aIndex, 0)
Player.SetPKLevel(aIndex, 3)	-- 3 = commoner, updates the name colour
Message.Send(aIndex, 1, "Your PK status has been cleared")
```

### Player.SetChatMute

`Player.SetChatMute(aIndex, seconds)` → `boolean`

Bans the character from chat for `seconds` (at most 10 years). 0 or less removes the ban.

```lua
Player.SetChatMute(aIndex, 600)
Message.Send(aIndex, 3, "You are muted for 10 minutes")
```

### Player.SetSkin

`Player.SetSkin(aIndex, monsterClass)` → `boolean`

Transforms the character into a monster look, `-1` removes the transformation. The character is shown again to everyone around.

```lua
Player.SetSkin(aIndex, 373)
Message.Send(aIndex, 1, "You have been transformed")
```

### Player.SetVIP

`Player.SetVIP(aIndex, level, expireTimestamp)` → `boolean`

Sets the account VIP level (`-1` = no VIP, up to 255) and the end time (Unix timestamp). Saves to the database at once and updates the client.

```lua
local days = 30
Player.SetVIP(aIndex, 1, os.time() + days * 86400)
Message.Send(aIndex, 1, "VIP active for " .. days .. " days")
```

### Player.GiveExperience

`Player.GiveExperience(aIndex, exp)` → `boolean`

Gives experience like killing a monster (buff bonuses are not applied). Returns `true` if the character levelled up, `false` otherwise (also when `exp` is 0 or less).

```lua
if Player.GiveExperience(aIndex, 5000000) then
    Message.Send(aIndex, 1, "Level up!")
end
```

### Player.BlockAction

`Player.BlockAction(aIndex, action, block)` → `boolean`

Blocks (`block = true`, the default) or allows (`false`) an action for the character. Not saved: cleared on logout and on Lua API reload. Returns `false` for an unknown action.

`action` values (`System\Constants.lua`): `ACTION_TRADE` `ACTION_TRADE_ANSWER` `ACTION_PARTY` `ACTION_DUEL` `ACTION_ITEM_DROP` `ACTION_ITEM_LOOT` `ACTION_ITEM_USE` `ACTION_ITEM_MOVE` `ACTION_ITEM_BUY_NPC` `ACTION_ITEM_SELL_NPC` `ACTION_OPEN_PERSONAL_STORE` `ACTION_BUY_PERSONAL_STORE` `ACTION_TELEPORT` `ACTION_GAIN_EXPERIENCE` `ACTION_NPC_INTERACTION` `ACTION_ATTACK` `ACTION_MAGIC` `ACTION_CANCEL_MAGIC` `ACTION_WHISPER` `ACTION_SPEAK` `ACTION_CASH_SHOP_USE` `ACTION_GUILD_JOIN` `ACTION_RESET` `ACTION_GUILD_CREATE` `ACTION_POST` `ACTION_GENS_CHAT` `ACTION_PVP`.

```lua
-- No trading and no shop selling during the event
Player.BlockAction(aIndex, ACTION_TRADE, true)
Player.BlockAction(aIndex, ACTION_ITEM_SELL_NPC, true)
```

## Client updates

These functions return nothing.

### Player.ReCalc

`Player.ReCalc(aIndex)` → nothing

Recalculates all stats (after changing points, items or the [option table](#option-table)) and updates the client.

```lua
Player.SetStat(aIndex, STAT_ENERGY, Player.GetStat(aIndex, STAT_ENERGY) + 100)
Player.ReCalc(aIndex)
```

### Player.SendInfo

`Player.SendInfo(aIndex)` → nothing

Recalculates the stats and resends all character information (position, experience, points, Zen, HP / MP, PK, resets, levels).

```lua
Player.SetReset(aIndex, 0)
Player.SetLevel(aIndex, 1)
Player.SendInfo(aIndex)
```

### Player.SendLevelUp

`Player.SendLevelUp(aIndex)` → nothing

Sends the normal level, free points and max HP / MP to the client.

```lua
Player.SetLevel(aIndex, Player.GetLevel(aIndex) + 1)
Player.SendLevelUp(aIndex)
```

### Player.SendMasterLevelUp

`Player.SendMasterLevelUp(aIndex)` → nothing

Sends the Master level-up effect and Master data to the client.

```lua
Player.SetMasterLevel(aIndex, Player.GetMasterLevel(aIndex) + 1)
Player.SendMasterLevelUp(aIndex)
```

### Player.SendLevels

`Player.SendLevels(aIndex)` → nothing

Resends the levels and points of all 3 level types (normal, Master, Majestic).

```lua
Player.SetMasterLevel(aIndex, 0)
Player.SetMajesticLevel(aIndex, 0)
Player.SendLevels(aIndex)
```

### Player.SendStats

`Player.SendStats(aIndex)` → nothing

Resends the character stats to the client.

```lua
Player.SetStat(aIndex, STAT_VITALITY, 500)
Player.ReCalc(aIndex)
Player.SendStats(aIndex)
```

### Player.SendMoney

`Player.SendMoney(aIndex)` → nothing

Resends the Zen amount to the client.

```lua
local p = Player.GetObject(aIndex)
p.Money = p.Money + 100000
Player.SendMoney(aIndex)
```

### Player.SendLife

`Player.SendLife(aIndex, max)` → nothing

Resends HP to the client. `max = true` sends the maximum HP, otherwise (default) the current HP.

```lua
Player.SendLife(aIndex, true)
Player.SendLife(aIndex, false)
```

### Player.SendMana

`Player.SendMana(aIndex, max)` → nothing

Resends MP to the client. `max = true` sends the maximum MP, otherwise (default) the current MP.

```lua
Player.SendMana(aIndex, true)
Player.SendMana(aIndex, false)
```

### Player.SendCommand

`Player.SendCommand(aIndex, type, cmd1, cmd2)` → nothing

Sends a command packet **from the server to the game client**: the client shows an event message or window. Each value is 0..255; `type` chooses the kind of command, `cmd1` / `cmd2` are its parameters, and their meaning belongs to the client. The GameServer itself uses for example `type 1` with `cmd1` = `2` / `3` at the Devil Square entrance NPC and `0x14` / `0x15` at the Blood Castle entrance NPC.

This is not the chat command system. Commands that players type (`/warehouse`, `/bless 10` ...) come **to** the server and are handled with `LuaCommands.xml` + `onLuaCommand` / `BridgeFunctionAttach("OnCommandManager", ...)`: see [Events and chat commands](LuaAPI-Events).

```lua
-- The same command the Blood Castle entrance NPC sends
Player.SendCommand(aIndex, 1, 0x15, 0)
```

### Player.SendEventTimer

`Player.SendEventTimer(aIndex, milliseconds, countUp, display, close)` → nothing

Shows a timer in the screen corner. `countUp = true` counts up instead of down (default `false`), `display` is the timer style (default 5), `close = true` removes the timer.

```lua
-- 5 minute countdown
Player.SendEventTimer(aIndex, 5 * 60 * 1000, false, 5, false)
-- later: remove it
Player.SendEventTimer(aIndex, 0, false, 5, true)
```

### Player.Fireworks

`Player.Fireworks(aIndex, count)` → nothing

Fireworks on the character. `count` 1..10 (default 1).

```lua
Player.GiveExperience(aIndex, 1000000)
Player.Fireworks(aIndex, 3)
```

### Player.ActionSend

`Player.ActionSend(aIndex, targetIndex, action)` → nothing

The character does an emote (greeting, clapping ...) towards `targetIndex` (the character itself if the target is not valid). `action` is the client emote number, 0..255.

```lua
local emote = 0 -- client emote number
Player.ActionSend(aIndex, aIndex, emote)
```

### Player.SetWindowText

`Player.SetWindowText(aIndex, text)` → nothing

Changes the game window title of the player's client (UTF-8, up to 255 bytes).

```lua
local title = "MU Online - " .. Player.GetName(aIndex)
Player.SetWindowText(aIndex, title)
```

## Actions

### Player.Disconnect

`Player.Disconnect(aIndex)` → nothing

Disconnects the player at once.

```lua
local banned = { ["00-11-22-33-44-55-1A2B3C4D"] = true }
if banned[Player.GetHardwareId(aIndex)] then
    Player.Disconnect(aIndex)
end
```

### Player.Logout

`Player.Logout(aIndex, type)` → `boolean`

Closes the game for the player. `type`: 0 exit game (default), 1 back to character select, 2 back to server select. Any other value returns `false`.

```lua
Message.Send(aIndex, 0, "Your character was changed, please log in again")
Player.Logout(aIndex, 1)
```

### Player.Save

`Player.Save(aIndex)` → `boolean`

Saves the character to the database now. Returns `true` if the character was found. Do not call it repeatedly: each call writes to the database.

```lua
Player.SetReset(aIndex, Player.GetReset(aIndex) + 1)
Player.Save(aIndex)
```

### Player.CheckItemAction

`Player.CheckItemAction(aIndex)` → `boolean`

`true` if creating or deleting items is safe now: no trade, no open window, not teleporting and not moving between servers. Check it before giving or taking items.

```lua
if Player.CheckItemAction(aIndex) then
    Item.Give(aIndex, { Index = 14 * 512 + 13, Count = 1 })
else
    Message.Send(aIndex, 3, "Close all windows and try again")
end
```

### Player.MoveGate

`Player.MoveGate(aIndex, gate)` → `boolean`

Moves the character to a gate (teleport gate number). `false` if the character is dead, has a window open, is not allowed to teleport, does not meet the gate level, or the gate does not exist.

```lua
if not Player.MoveGate(aIndex, 17) then
    Message.Send(aIndex, 3, "You cannot move now")
end
```

### Player.MoveTo

`Player.MoveTo(aIndex, map, x, y)` → `boolean`

Teleports the character to `map, x, y` (x and y 0..255). The map must exist on this GameServer, otherwise it returns `false`.

```lua
if Map.Exists(MAP_DEVIAS) then
    Player.MoveTo(aIndex, MAP_DEVIAS, 210, 40)
end
```

### Player.OpenWarehouse

`Player.OpenWarehouse(aIndex)` → `boolean`

Opens the warehouse without an NPC. `false` if the character is dead or another window is open.

```lua
if not Player.OpenWarehouse(aIndex) then
    Message.Send(aIndex, 3, "Close the open window first")
end
```

### Player.ResetMasterTree

`Player.ResetMasterTree(aIndex, group)` → `boolean`

Resets the Master skill tree and gives the Master points back. `group` 0 / 1 / 2 resets one tree group, `-1` (default) resets all. `false` if the character is not a master or has no skills in that group.

```lua
if Player.ResetMasterTree(aIndex, -1) then
    Message.Send(aIndex, 1, "Master skill tree reset")
end
```

### Player.ResetMajesticTree

`Player.ResetMajesticTree(aIndex)` → `boolean`

Resets the Majestic skill tree. Returns `true` if the character was found.

```lua
Player.ResetMajesticTree(aIndex)
Message.Send(aIndex, 1, "Majestic skill tree reset")
```

### Player.SummonMonster

`Player.SummonMonster(aIndex, class, lifePercent, defensePercent, damagePercent)` → `number`

Creates a monster that follows and fights for the character. The percent values (0..10000, default 0) add life, defense and damage on top of the monster's normal values. Returns the monster index, or `-1` if the character already has a summon, the class does not exist or the map does not allow summons.

```lua
local summon = Player.SummonMonster(aIndex, 26, 100, 50, 50)
if summon == -1 then
    Message.Send(aIndex, 3, "You cannot summon here")
end
```

### Player.KillSummon

`Player.KillSummon(aIndex)` → nothing

Removes the character's summoned monster.

```lua
Player.KillSummon(aIndex)
Message.Send(aIndex, 1, "Your summon is gone")
```

## Coin (Cash Shop)

This version has no WCoinP: it is always `0` and the WCoinP argument is ignored.

Coins by type (Zen, WCoin, Goblin Point, Ruud) with one function: see [Library](LuaAPI-Library#coins-by-type).

### Coin.Get

`Coin.Get(aIndex)` → `table`

Table `{ WCoinC, WCoinP, GoblinPoint }`. All values are 0 if the character is not logged in.

```lua
local coin = Coin.Get(aIndex)
Message.Send(aIndex, 1, "WCoinC: " .. coin.WCoinC .. ", Goblin Points: " .. coin.GoblinPoint)
```

### Coin.Add

`Coin.Add(aIndex, wcoinC, wcoinP, goblin)` → `boolean`

Adds coins, saves to the database at once and updates the client. Negative values add nothing; a total never goes above 2,147,483,647. `false` if the character is not in game.

```lua
if Coin.Add(aIndex, 500, 0, 100) then
    Message.Send(aIndex, 1, "You received 500 WCoinC and 100 Goblin Points")
end
```

### Coin.Sub

`Coin.Sub(aIndex, wcoinC, wcoinP, goblin)` → `boolean`

Takes coins, saves to the database at once and updates the client. If there are not enough, nothing is taken and it returns `false`.

```lua
if Coin.Sub(aIndex, 100, 0, 0) then
    Message.Send(aIndex, 1, "100 WCoinC taken")
else
    Message.Send(aIndex, 3, "Not enough WCoinC")
end
```

## Option table

45 bonuses a script can give to a character. They are added every time the character's stats are calculated.

The table is not saved: it is cleared on logout and on Lua API reload (the GameServer recalculates the stats of those characters at reload). Set it again in `onPlayerLogin`.

If several modules give bonuses, use [OptionBonus](LuaAPI-Library#optionbonus): each module sets its own part and the parts are added together.

| Fields |
|---|
| `AddDamage` `AddPhysiDamage` `AddMagicDamage` `AddCurseDamage` `AddDefense` `AddDefenseRate` `AddElementalDamage` `AddElementalDefense` `AddSpeed` |
| `AddMaxHP` `AddMaxMP` `AddMaxBP` `AddMaxSD` `AddHPRecoveryRate` `AddMPRecoveryRate` `AddBPRecoveryRate` `AddSDRecoveryRate` |
| `AddDamageReduction` `AddDamageDecrease` `AddDamageReflect` `AddCriticalDamage` `AddExcellentDamage` `AddCriticalDamageRate` `AddExcellentDamageRate` |
| `AddIgnoreDefenseRate` `AddDoubleDamageRate` `AddTripleDamageRate` `AddFullDamageReflectRate` |
| `AddDefensiveFullHPRestoreRate` `AddDefensiveFullSDRestoreRate` `AddOffensiveFullHPRestoreRate` `AddOffensiveFullSDRestoreRate` |
| `MulDamage` `MulPhysiDamage` `MulMagicDamage` `MulCurseDamage` `MulDefense` `MulElementalDamage` `MulElementalDefense` (percent) |
| `MulMaxHP` `MulMaxMP` `MulMaxBP` `MulMaxSD` (percent) `CombatPower` `ExpRate` (percent) |

```lua
function VipBonus_OnLogin(aIndex)
    if Player.GetVIP(aIndex) > 0 then
        Player.SetOptionTable(aIndex, { AddDamage = 50, MulMaxHP = 10, ExpRate = 20 })
        Player.ReCalc(aIndex)
    end
end

BridgeFunctionAttach("OnCharacterEntry", "VipBonus_OnLogin")
```

### Player.GetOptionTable

`Player.GetOptionTable(aIndex)` → `table`

Table with all 45 fields; a field that was never set is 0. A character that is not logged in gives a table of zeros.

```lua
local opt = Player.GetOptionTable(aIndex)
Message.Send(aIndex, 1, "Script damage bonus: " .. opt.AddDamage)
```

### Player.SetOptionTable

`Player.SetOptionTable(aIndex, table)` → `boolean`

Stores the values. Missing fields keep their value. Call `Player.ReCalc(aIndex)` to apply. `false` if the character is not in game or the second argument is not a table.

```lua
local opt = Player.GetOptionTable(aIndex)
Player.SetOptionTable(aIndex, { AddDefense = opt.AddDefense + 100 })
Player.ReCalc(aIndex)
```

## Player object

`Player.GetObject(aIndex)` (or `Player.GetObjectByName(name)`) returns an object whose fields read and write the character directly. Every access asks the GameServer at that moment, so values are never out of date. When the character leaves the game, reads return `nil` and writes do nothing, even if another character gets the same index.

```lua
local p = Player.GetObject(aIndex)
if p then
    p.Money = p.Money + 10000
    p.Life = p.MaxLife
    Message.Send(p.Index, 1, p.Name .. " level " .. p.Level)
end
```

| | Fields |
|---|---|
| Read and write | `Level` `MasterLevel` `MajesticLevel` `Reset` `LevelUpPoint` `MasterPoint` `MajesticPoint` `Money` `Ruud` `PKLevel` `PKCount` `PKTimer` `Skin` `Strength` `Dexterity` `Vitality` `Energy` `Leadership` `Life` `MaxLife` `Mana` `MaxMana` `Shield` `MaxShield` `BP` `MaxBP` |
| Read only | `Index` `Name` `Account` `CharacterID` `Class` `Map` `X` `Y` `TotalLevel` `Evolution` `Experience` `NextExperience` `VIP` `VIPExpire` `Authority` `CodePage` `PartyNumber` `GuildNumber` `GuildName` `GuildStatus` `GensFamily` `GensContribution` `IsLive` `IsOffline` `IsGameMaster` |

Writing a read-only or unknown field is an error. `Player.IsObjectValid(p)` returns `true` while the object still points to the same character in game.

---
Next: [Item functions](LuaAPI-Items)
