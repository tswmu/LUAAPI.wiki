# All functions

Every function of the TSWMU LuaAPI on one page. Click a name to see its arguments, details and an example.

**307 functions.**

## Characters and coins (112)

| Function | What it does |
|---|---|
| [Player.IsOnline](LuaAPI-Player#playerisonline) | `true` if `aIndex` is a character that is in game. |
| [Player.IsOffline](LuaAPI-Player#playerisoffline) | `true` if the character is in offline mode (off-attack / off-store): it stays in game but nobody is playing it. |
| [Player.GetName](LuaAPI-Player#playergetname) | Character name. |
| [Player.GetAccount](LuaAPI-Player#playergetaccount) | Account name (login) of the character. |
| [Player.GetAccountID](LuaAPI-Player#playergetaccountid) | Account ID number in the database. |
| [Player.GetCharacterID](LuaAPI-Player#playergetcharacterid) | Character ID number in the database. |
| [Player.GetIndexByName](LuaAPI-Player#playergetindexbyname) | `aIndex` of the in-game character with this name (upper / lower case does not matter). |
| [Player.GetClass](LuaAPI-Player#playergetclass) | Character class, one of the `CLASS_*` constants (`CLASS_DW`, `CLASS_DK`, `CLASS_FE` ...). |
| [Player.GetDBClass](LuaAPI-Player#playergetdbclass) | Class value stored in the database. |
| [Player.GetEvolution](LuaAPI-Player#playergetevolution) | Number of class evolutions done, from 0 (none) to 3. |
| [Player.GetVIP](LuaAPI-Player#playergetvip) | VIP level of the account. |
| [Player.GetVIPExpire](LuaAPI-Player#playergetvipexpire) | Time when the VIP ends, as a Unix timestamp (seconds, same unit as `os.time()`). |
| [Player.GetAuthority](LuaAPI-Player#playergetauthority) | Authority value of the character (the value that marks normal players and GMs). |
| [Player.IsGameMaster](LuaAPI-Player#playerisgamemaster) | `true` for a GM character whose GM rights are switched on (`.auth`). |
| [Player.HasAdminFlag](LuaAPI-Player#playerhasadminflag) | `true` if the character is a GM and has the admin right `flag`. |
| [Player.GetCodePage](LuaAPI-Player#playergetcodepage) | Code page of the player's client, which tells the client language. |
| [Player.GetIP](LuaAPI-Player#playergetip) | IP address of the player. |
| [Player.GetMac](LuaAPI-Player#playergetmac) | MAC address sent by the player's client. |
| [Player.GetDiskSerial](LuaAPI-Player#playergetdiskserial) | Serial number of the player's disk, as a number. |
| [Player.GetHardwareId](LuaAPI-Player#playergethardwareid) | Machine ID: MAC address and disk serial (8 hex digits) joined by `-`. |
| [Player.GetLevel](LuaAPI-Player#playergetlevel) | Normal level of the character. |
| [Player.GetMasterLevel](LuaAPI-Player#playergetmasterlevel) | Master level of the character (0 if not a master yet). |
| [Player.GetMajesticLevel](LuaAPI-Player#playergetmajesticlevel) | Majestic level of the character. |
| [Player.GetTotalLevel](LuaAPI-Player#playergettotallevel) | Normal + Master + Majestic level. |
| [Player.GetLevelUpPoint](LuaAPI-Player#playergetleveluppoint) | Unspent stat points (normal level). |
| [Player.GetMasterPoint](LuaAPI-Player#playergetmasterpoint) | Unspent Master skill tree points. |
| [Player.GetMajesticPoint](LuaAPI-Player#playergetmajesticpoint) | Unspent Majestic skill tree points. |
| [Player.GetUsedMasterPoints](LuaAPI-Player#playergetusedmasterpoints) | Points spent in the Master skill tree (sum of the levels of all Master skills). |
| [Player.GetExperience](LuaAPI-Player#playergetexperience) | Current experience. |
| [Player.GetNextExperience](LuaAPI-Player#playergetnextexperience) | Experience needed for the next level. |
| [Player.GetLastGainedExp](LuaAPI-Player#playergetlastgainedexp) | Amount of the last experience the character received. |
| [Player.GetReset](LuaAPI-Player#playergetreset) | Reset count of the character. |
| [Player.GetStat](LuaAPI-Player#playergetstat) | Base stat (the points the character has put in). |
| [Player.GetAddStat](LuaAPI-Player#playergetaddstat) | Stat added by items, buffs and other bonuses. |
| [Player.GetTotalStat](LuaAPI-Player#playergettotalstat) | Base stat + added stat. |
| [Player.GetDefaultStat](LuaAPI-Player#playergetdefaultstat) | Starting value of the stat for the character's class. |
| [Player.GetMoney](LuaAPI-Player#playergetmoney) | Zen in the inventory. |
| [Player.GetRuud](LuaAPI-Player#playergetruud) | Ruud of the character. |
| [Player.GetTradeZen](LuaAPI-Player#playergettradezen) | Zen the character has placed in the open trade window, 0 if no trade is open. |
| [Player.GetPKCount](LuaAPI-Player#playergetpkcount) | Kill count used for the PK status. |
| [Player.GetPKLevel](LuaAPI-Player#playergetpklevel) | PK level, 0..6: 3 is normal, values above 3 are murderer levels (6 = murderer level 3), values below 3 are hero levels. |
| [Player.GetPKTimer](LuaAPI-Player#playergetpktimer) | PK points left: how much the character still has to "pay" before the PK status ends. |
| [Player.GetPKTotalCount](LuaAPI-Player#playergetpktotalcount) | Total number of players this character has killed (statistics, does not go down). |
| [Player.GetMuteTime](LuaAPI-Player#playergetmutetime) | Seconds of chat ban left, 0 if the character is not muted. |
| [Player.GetPartyNumber](LuaAPI-Player#playergetpartynumber) | Party number, `-1` if the character is not in a party. |
| [Player.GetGuildNumber](LuaAPI-Player#playergetguildnumber) | Guild number, 0 if the character has no guild. |
| [Player.GetGuildName](LuaAPI-Player#playergetguildname) | Guild name, `""` if the character has no guild. |
| [Player.GetGuildStatus](LuaAPI-Player#playergetguildstatus) | Rank in the guild: 128 guild master, 64 assistant, 32 battle master, 0 member, `-1` no guild. |
| [Player.GetGuildUnionNumber](LuaAPI-Player#playergetguildunionnumber) | Alliance number of the character's guild, 0 if no guild or no alliance. |
| [Player.GetGuildUnionName](LuaAPI-Player#playergetguildunionname) | Name of the alliance (the alliance master guild), `""` if none. |
| [Player.GetGuildRelationship](LuaAPI-Player#playergetguildrelationship) | Guild relationship between two characters: 0 none, 1 alliance, 2 rival, 4 alliance master, 8 rival master. |
| [Player.GetGensFamily](LuaAPI-Player#playergetgensfamily) | Gens family: 0 none, 1 Duprian, 2 Vanert. |
| [Player.GetGensRank](LuaAPI-Player#playergetgensrank) | Gens ranking position. |
| [Player.GetGensSymbol](LuaAPI-Player#playergetgenssymbol) | Gens symbol level (the badge level). |
| [Player.GetGensContribution](LuaAPI-Player#playergetgenscontribution) | Gens contribution points. |
| [Player.GetCastleSiegeSide](LuaAPI-Player#playergetcastlesiegeside) | Castle Siege side: 0 none, 1 defense, 2 or more attack sides. |
| [Player.GetQuestState](LuaAPI-Player#playergetqueststate) | State of a class-change quest: 0 not started, 1 accepted, 2 complete, 3 cleared, 255 when the quest does not exist or the character has no data for it. |
| [Player.GetSkin](LuaAPI-Player#playergetskin) | Transformation (monster class the character looks like), `-1` if none. |
| [Player.GetInterface](LuaAPI-Player#playergetinterface) | Name of the window the character has open, `"interface_none"` if no window is open (for example `"interface_shop"`, `"interface_warehouse"`, `"interface_chaos_machine"`). |
| [Player.GetAccumulatedDamage](LuaAPI-Player#playergetaccumulateddamage) | Damage counter the server uses to wear down weapon durability. |
| [Player.GetDeathLocation](LuaAPI-Player#playergetdeathlocation) | Place of the last death in this login session: 3 numbers. |
| [Player.GetItem](LuaAPI-Player#playergetitem) | Item in an inventory slot (equipment slots included), as an item table ([Item functions](LuaAPI-Items#item-table)). |
| [Player.IsActionBlocked](LuaAPI-Player#playerisactionblocked) | `true` if the action is blocked by `Player.BlockAction`. |
| [Player.SetLevel](LuaAPI-Player#playersetlevel) | Sets the normal level (1 to the server maximum). |
| [Player.SetMasterLevel](LuaAPI-Player#playersetmasterlevel) | Sets the Master level (0 to the server maximum). |
| [Player.SetMajesticLevel](LuaAPI-Player#playersetmajesticlevel) | Sets the Majestic level (0 to the server maximum). |
| [Player.SetLevelUpPoint](LuaAPI-Player#playersetleveluppoint) | Sets the unspent stat points. |
| [Player.SetMasterPoint](LuaAPI-Player#playersetmasterpoint) | Sets the unspent Master points and updates the client. |
| [Player.SetMajesticPoint](LuaAPI-Player#playersetmajesticpoint) | Sets the unspent Majestic points and updates the client. |
| [Player.SetStat](LuaAPI-Player#playersetstat) | Sets a base stat (`STAT_*`). |
| [Player.SetMoney](LuaAPI-Player#playersetmoney) | Sets the Zen and updates the client. |
| [Player.SetRuud](LuaAPI-Player#playersetruud) | Sets the Ruud and updates the client. |
| [Player.AddRuud](LuaAPI-Player#playeraddruud) | Adds Ruud; a negative amount takes Ruud. |
| [Player.SetReset](LuaAPI-Player#playersetreset) | Sets the reset count. |
| [Player.SetPKCount](LuaAPI-Player#playersetpkcount) | Sets the PK kill count. |
| [Player.SetPKLevel](LuaAPI-Player#playersetpklevel) | Sets the PK level, 0..6 (3 = normal, 6 = murderer level 3), and updates the name colour. |
| [Player.SetPKTimer](LuaAPI-Player#playersetpktimer) | Sets the PK points left (see `Player.GetPKTimer`). |
| [Player.SetChatMute](LuaAPI-Player#playersetchatmute) | Bans the character from chat for `seconds` (at most 10 years). |
| [Player.SetSkin](LuaAPI-Player#playersetskin) | Transforms the character into a monster look, `-1` removes the transformation. |
| [Player.SetVIP](LuaAPI-Player#playersetvip) | Sets the account VIP level (`-1` = no VIP, up to 255) and the end time (Unix timestamp). |
| [Player.GiveExperience](LuaAPI-Player#playergiveexperience) | Gives experience like killing a monster (buff bonuses are not applied). |
| [Player.BlockAction](LuaAPI-Player#playerblockaction) | Blocks (`block = true`, the default) or allows (`false`) an action for the character. |
| [Player.ReCalc](LuaAPI-Player#playerrecalc) | Recalculates all stats (after changing points, items or the [option table](#option-table)) and updates the client. |
| [Player.SendInfo](LuaAPI-Player#playersendinfo) | Recalculates the stats and resends all character information (position, experience, points, Zen, HP / MP, PK, resets, levels). |
| [Player.SendLevelUp](LuaAPI-Player#playersendlevelup) | Sends the normal level, free points and max HP / MP to the client. |
| [Player.SendMasterLevelUp](LuaAPI-Player#playersendmasterlevelup) | Sends the Master level-up effect and Master data to the client. |
| [Player.SendLevels](LuaAPI-Player#playersendlevels) | Resends the levels and points of all 3 level types (normal, Master, Majestic). |
| [Player.SendStats](LuaAPI-Player#playersendstats) | Resends the character stats to the client. |
| [Player.SendMoney](LuaAPI-Player#playersendmoney) | Resends the Zen amount to the client. |
| [Player.SendLife](LuaAPI-Player#playersendlife) | Resends HP to the client. |
| [Player.SendMana](LuaAPI-Player#playersendmana) | Resends MP to the client. |
| [Player.SendCommand](LuaAPI-Player#playersendcommand) | Sends a command packet **from the server to the game client**: the client shows an event message or window. |
| [Player.SendEventTimer](LuaAPI-Player#playersendeventtimer) | Shows a timer in the screen corner. |
| [Player.Fireworks](LuaAPI-Player#playerfireworks) | Fireworks on the character. |
| [Player.ActionSend](LuaAPI-Player#playeractionsend) | The character does an emote (greeting, clapping ...) towards `targetIndex` (the character itself if the target is not valid). |
| [Player.SetWindowText](LuaAPI-Player#playersetwindowtext) | Changes the game window title of the player's client (UTF-8, up to 255 bytes). |
| [Player.Disconnect](LuaAPI-Player#playerdisconnect) | Disconnects the player at once. |
| [Player.Logout](LuaAPI-Player#playerlogout) | Closes the game for the player. |
| [Player.Save](LuaAPI-Player#playersave) | Saves the character to the database now. |
| [Player.CheckItemAction](LuaAPI-Player#playercheckitemaction) | `true` if creating or deleting items is safe now: no trade, no open window, not teleporting and not moving between servers. |
| [Player.MoveGate](LuaAPI-Player#playermovegate) | Moves the character to a gate (teleport gate number). |
| [Player.MoveTo](LuaAPI-Player#playermoveto) | Teleports the character to `map, x, y` (x and y 0..255). |
| [Player.OpenWarehouse](LuaAPI-Player#playeropenwarehouse) | Opens the warehouse without an NPC. |
| [Player.ResetMasterTree](LuaAPI-Player#playerresetmastertree) | Resets the Master skill tree and gives the Master points back. |
| [Player.ResetMajesticTree](LuaAPI-Player#playerresetmajestictree) | Resets the Majestic skill tree. |
| [Player.SummonMonster](LuaAPI-Player#playersummonmonster) | Creates a monster that follows and fights for the character. |
| [Player.KillSummon](LuaAPI-Player#playerkillsummon) | Removes the character's summoned monster. |
| [Coin.Get](LuaAPI-Player#coinget) | Table `{ WCoinC, WCoinP, GoblinPoint }`. |
| [Coin.Add](LuaAPI-Player#coinadd) | Adds coins, saves to the database at once and updates the client. |
| [Coin.Sub](LuaAPI-Player#coinsub) | Takes coins, saves to the database at once and updates the client. |
| [Player.GetOptionTable](LuaAPI-Player#playergetoptiontable) | Table with all 45 fields; a field that was never set is 0. |
| [Player.SetOptionTable](LuaAPI-Player#playersetoptiontable) | Stores the values. |

## Server, objects, monsters, maps, messages, config, log, util (81)

| Function | What it does |
|---|---|
| [Server.GetCode](LuaAPI-Functions#servergetcode) | Code of this GameServer (the ServerCode of its configuration). |
| [Server.GetName](LuaAPI-Functions#servergetname) | Name of this GameServer (`ServerName` in its configuration). |
| [Server.GetOnlineCount](LuaAPI-Functions#servergetonlinecount) | Number of players on this GameServer. |
| [Server.GetMaxUser](LuaAPI-Functions#servergetmaxuser) | Maximum number of players this GameServer accepts. |
| [Server.GetVersion](LuaAPI-Functions#servergetversion) | Client version accepted by the server, as five numbers separated by dots (`A.BB.CC.D.E`, for example `"1.04.xx.x.x"`). |
| [Server.GetMode](LuaAPI-Functions#servergetmode) | Server type: `0` PvP, `1` non-PvP, `2` Golden PvP, `3` Golden non-PvP. |
| [Server.IsNonPvP](LuaAPI-Functions#serverisnonpvp) | `true` when PvP is turned off on this GameServer. |
| [Server.GetClassPointsPerLevel](LuaAPI-Functions#servergetclasspointsperlevel) | Level-up points a character class gets on each new level. |
| [Server.Is28Option](LuaAPI-Functions#serveris28option) | Always `true`: the +28 item option is always on in this version. |
| [Server.GetLanguage](LuaAPI-Functions#servergetlanguage) | Name of the language file the server uses (from the `Lang` folder). |
| [Object.GetUserRange](LuaAPI-Functions#objectgetuserrange) | Two values: the lowest and the highest character index. |
| [Object.GetMonsterRange](LuaAPI-Functions#objectgetmonsterrange) | Two values: the lowest and the highest monster index. |
| [Object.GetSummonRange](LuaAPI-Functions#objectgetsummonrange) | Two values: the lowest and the highest index used by summoned monsters. |
| [Object.GetMaxIndex](LuaAPI-Functions#objectgetmaxindex) | Highest object index on this GameServer. |
| [Object.GetMaxItem](LuaAPI-Functions#objectgetmaxitem) | Maximum number of items that can lie on the ground of one map. |
| [Object.GetType](LuaAPI-Functions#objectgettype) | Kind of object: `0` empty (`OBJECT_NONE`), `1` character (`OBJECT_USER`), `2` monster (`OBJECT_MONSTER`), `3` NPC (`OBJECT_NPC`), `5` item on the ground (`OBJECT_ITEM`). |
| [Object.GetConnectStatus](LuaAPI-Functions#objectgetconnectstatus) | `0` empty (`OBJECT_OFFLINE`), `1` connected (`OBJECT_CONNECTED`), `2` logged in (`OBJECT_LOGGED`), `3` in game (`OBJECT_ONLINE`). |
| [Object.GetName](LuaAPI-Functions#objectgetname) | Name of the character, monster or NPC. |
| [Object.GetClass](LuaAPI-Functions#objectgetclass) | Character class (`CLASS_*`) or monster ID. |
| [Object.GetMap](LuaAPI-Functions#objectgetmap) | Map number where the object is (`MAP_*`). |
| [Object.GetX](LuaAPI-Functions#objectgetx) | X position (cell, 0..255) of the object. |
| [Object.GetY](LuaAPI-Functions#objectgety) | Y position (cell, 0..255) of the object. |
| [Object.GetDirection](LuaAPI-Functions#objectgetdirection) | Direction the object is facing, `0`..`7`. |
| [Object.GetTarget](LuaAPI-Functions#objectgettarget) | For a monster: the object it is attacking. |
| [Object.IsLive](LuaAPI-Functions#objectislive) | `true` if the character or monster exists and is alive. |
| [Object.Warp](LuaAPI-Functions#objectwarp) | Moves a character or monster to `x, y` (each clamped to 0..255) inside its current map. |
| [Object.Kill](LuaAPI-Functions#objectkill) | Kills a character or monster. |
| [Object.ViewportCreate](LuaAPI-Functions#objectviewportcreate) | Shows the object again to the players around it. |
| [Object.ViewportDestroy](LuaAPI-Functions#objectviewportdestroy) | Hides the object from the players around it. |
| [Object.ForEachPlayer](LuaAPI-Functions#objectforeachplayer) | Calls `callback(aIndex)` for every character in game on this GameServer. |
| [Object.ForEachPlayerOnMap](LuaAPI-Functions#objectforeachplayeronmap) | Calls `callback(aIndex)` for every character in game on one map. |
| [Object.ForEach](LuaAPI-Functions#objectforeach) | Calls `callback(index)` for every character, monster and NPC that exists. |
| [Object.ForEachMonster](LuaAPI-Functions#objectforeachmonster) | Calls `callback(index)` for every monster that is alive in the world, on every map. |
| [Object.ForEachMonsterOnMap](LuaAPI-Functions#objectforeachmonsteronmap) | Calls `callback(index)` for every living monster on one map. |
| [Object.ForEachMonsterByClass](LuaAPI-Functions#objectforeachmonsterbyclass) | Calls `callback(index)` for every living monster of one class (monster ID), on every map. |
| [Object.ForEachPartyMember](LuaAPI-Functions#objectforeachpartymember) | Calls `callback(aIndex)` for every party member in game on this GameServer. |
| [Object.ForEachGuildMember](LuaAPI-Functions#objectforeachguildmember) | Calls `callback(aIndex)` for every guild member in game on this GameServer. |
| [Object.ForEachNearby](LuaAPI-Functions#objectforeachnearby) | Calls `callback(index)` for every living character and monster in game on the same map (and instance) within `range` cells (0..255) of the object. |
| [Object.CountPlayersOnMap](LuaAPI-Functions#objectcountplayersonmap) | Number of characters in game on a map. |
| [Object.CountMonstersOnMap](LuaAPI-Functions#objectcountmonstersonmap) | Number of living monsters on a map. |
| [Object.GetPower](LuaAPI-Functions#objectgetpower) | Current value of HP, MP, SD or AG. |
| [Object.GetMaxPower](LuaAPI-Functions#objectgetmaxpower) | Maximum value (base + added part). |
| [Object.GetAddPower](LuaAPI-Functions#objectgetaddpower) | Only the added part of the maximum (from items, buffs ...). |
| [Object.SetPower](LuaAPI-Functions#objectsetpower) | Sets the current value. |
| [Object.SetMaxPower](LuaAPI-Functions#objectsetmaxpower) | Sets the maximum (at least 1); if the current value is higher it is lowered to the new maximum, then both are sent to the client. |
| [Object.GetCombatStat](LuaAPI-Functions#objectgetcombatstat) | Current value of a combat stat (names in the table above). |
| [Object.SetCombatStat](LuaAPI-Functions#objectsetcombatstat) | Sets a combat stat until the next stat calculation. |
| [Monster.Create](LuaAPI-Functions#monstercreate) | Spawns a monster and returns its index (`-1` on error). |
| [Monster.CreateInArea](LuaAPI-Functions#monstercreateinarea) | Spawns `count` monsters (1..200, default 1) at random points of the area `x1, y1` - `x2, y2`. |
| [Monster.CreateEx](LuaAPI-Functions#monstercreateex) | Spawns a monster with custom stats and returns its index (`-1` on error). |
| [Monster.Delete](LuaAPI-Functions#monsterdelete) | Removes a monster spawned by a script or a GM command. |
| [Monster.GetTopDamageDealer](LuaAPI-Functions#monstergettopdamagedealer) | Index of the character that did the most damage to the monster, `-1` if none. |
| [Monster.GetAttr](LuaAPI-Functions#monstergetattr) | Data of a monster class from `Monster.xml`, or `nil` if the class does not exist. |
| [Monster.WatchRespawn](LuaAPI-Functions#monsterwatchrespawn) | Turns the `onMonsterRespawn` event on (`true`, default) or off (`false`) for one monster class. |
| [Skill.Watch](LuaAPI-Functions#skillwatch) | Turns the `onUseSkill` event on (`true`, default) or off (`false`) for one skill number. |
| [Party.GetCount](LuaAPI-Functions#partygetcount) | Number of members in the party. |
| [Party.GetMember](LuaAPI-Functions#partygetmember) | Index of member `n` (1..5, 1 = leader). |
| [Map.GetName](LuaAPI-Functions#mapgetname) | Name of the map. |
| [Map.Exists](LuaAPI-Functions#mapexists) | `true` if the map is hosted on this GameServer. |
| [Map.GetAttr](LuaAPI-Functions#mapgetattr) | Attribute bits of a cell: 1 safe zone, 2 standing, 4 / 8 / 16 blocked. |
| [Map.CheckAttr](LuaAPI-Functions#mapcheckattr) | `true` if the cell has any of the bits of `attr`. |
| [Map.Fireworks](LuaAPI-Functions#mapfireworks) | Fireworks at a point, shown to the players near it. |
| [Message.Send](LuaAPI-Functions#messagesend) | Sends a message to one player. |
| [Message.SendAll](LuaAPI-Functions#messagesendall) | Sends a message to everyone on this GameServer. |
| [Message.SendGlobal](LuaAPI-Functions#messagesendglobal) | Sends a message to every GameServer through Server_Link (this one included). |
| [Message.Box](LuaAPI-Functions#messagebox) | Shows a message box in the centre of the screen of one player. |
| [Message.BoxAll](LuaAPI-Functions#messageboxall) | Shows a message box to every player in game on this GameServer. |
| [Message.NpcSay](LuaAPI-Functions#messagenpcsay) | The NPC (or monster) says `text` to one player. |
| [Message.Post](LuaAPI-Functions#messagepost) | Shows a `/post` style line, sent by `name`, to everyone on this GameServer. |
| [Message.GetText](LuaAPI-Functions#messagegettext) | Text number `id` from the server language file. |
| [Config.ReadNumber](LuaAPI-Functions#configreadnumber) | Number from an INI file. |
| [Config.ReadString](LuaAPI-Functions#configreadstring) | Text from an INI file. |
| [Config.SaveString](LuaAPI-Functions#configsavestring) | Writes a value to an INI file. |
| [Log.Add](LuaAPI-Functions#logadd) | Writes a normal line to the GameServer log (with a `[Lua]` prefix). |
| [Log.AddC](LuaAPI-Functions#logaddc) | Writes a line to the GameServer log: `1` = red (error), `3` = yellow (warning), anything else = normal. |
| [Util.Random](LuaAPI-Functions#utilrandom) | Random integer in [min, max] (both included). |
| [Util.LargeRandom](LuaAPI-Functions#utillargerandom) | Random integer in [0, 4294967295]. |
| [Util.GetTick](LuaAPI-Functions#utilgettick) | Milliseconds since the machine started. |
| [Util.ArgNumber](LuaAPI-Functions#utilargnumber) | Word number `pos` (starting at 0) of `text` as a number. |
| [Util.ArgString](LuaAPI-Functions#utilargstring) | Word number `pos` (starting at 0) of `text`. |
| [Event.Refresh](LuaAPI-Functions#eventrefresh) | Tells the GameServer which `on...` event functions now exist, so it starts sending them. |

## Inventory, warehouse, items, buffs (48)

| Function | What it does |
|---|---|
| [Inventory.GetSizes](LuaAPI-Items#inventorygetsizes) | Three values: number of equipment slots (12), end of the main inventory (76), total number of inventory slots (239). |
| [Inventory.CountItem](LuaAPI-Items#inventorycountitem) | Number of items with this code in the inventory. |
| [Inventory.FreeSlots](LuaAPI-Items#inventoryfreeslots) | Number of free 1x1 cells in the inventory. |
| [Inventory.HasSpaceForItem](LuaAPI-Items#inventoryhasspaceforitem) | `true` if one item of this code fits in the inventory (uses the item size). |
| [Inventory.HasSpace](LuaAPI-Items#inventoryhasspace) | `true` if an item of `width` x `height` cells fits. |
| [Inventory.DeleteSlot](LuaAPI-Items#inventorydeleteslot) | Deletes the item in one slot, equipment slots included (stats and the character look are updated). |
| [Inventory.DeleteItems](LuaAPI-Items#inventorydeleteitems) | Deletes exactly `count` items (default 1) of this code. |
| [Inventory.SetItem](LuaAPI-Items#inventorysetitem) | Changes only the fields given in the table: `Level`, `Durability`, `Skill`, `Luck`, `Option`, `Exc`, `Ancient`, `Harmony`, `Option380`, `Sockets`, `SocketBonus`. |
| [Inventory.SendSlot](LuaAPI-Items#inventorysendslot) | Sends one inventory slot to the client again. |
| [Inventory.SendList](LuaAPI-Items#inventorysendlist) | Sends the whole inventory to the client again. |
| [Inventory.ReduceDurability](LuaAPI-Items#inventoryreducedurability) | Lowers the durability of the item in `slot` by `amount` (at most 255 at once), like normal wear. |
| [Warehouse.GetItem](LuaAPI-Items#warehousegetitem) | Item in a warehouse slot. |
| [Warehouse.CountItem](LuaAPI-Items#warehousecountitem) | Number of items with this code in the warehouse. |
| [EventInventory.GetSize](LuaAPI-Items#eventinventorygetsize) | Number of slots of the event inventory. |
| [EventInventory.GetItem](LuaAPI-Items#eventinventorygetitem) | Item in an event inventory slot, `nil` if empty or out of range. |
| [EventInventory.CountItem](LuaAPI-Items#eventinventorycountitem) | Number of items with this code in the event inventory. |
| [MuunInventory.GetSizes](LuaAPI-Items#muuninventorygetsizes) | Two values: equipped Muun slots (3), total Muun inventory slots (103). |
| [MuunInventory.GetItem](LuaAPI-Items#muuninventorygetitem) | Item in a Muun inventory slot (equipped slots included), `nil` if empty or out of range. |
| [MuunInventory.CountItem](LuaAPI-Items#muuninventorycountitem) | Number of items with this code in the Muun inventory. |
| [MuunInventory.DeleteSlot](LuaAPI-Items#muuninventorydeleteslot) | Deletes a Muun from the Muun inventory and updates the client. |
| [Item.Give](LuaAPI-Items#itemgive) | Creates the item in the right inventory (main, event or Muun). |
| [Item.Drop](LuaAPI-Items#itemdrop) | Drops the item on the ground. |
| [Item.GiveBag](LuaAPI-Items#itemgivebag) | Opens a random item bag (`ItemBag` GUID number or name) into the inventory. |
| [Item.DropBag](LuaAPI-Items#itemdropbag) | Drops the items of a random item bag on the ground; the character is the owner. |
| [Item.GremoryAdd](LuaAPI-Items#itemgremoryadd) | Sends the item to the Gremory Case. |
| [Item.GremoryFreeSlots](LuaAPI-Items#itemgremoryfreeslots) | Free slots of the Gremory Case. |
| [Item.IsValid](LuaAPI-Items#itemisvalid) | `true` if the item exists in the item list. |
| [Item.GetName](LuaAPI-Items#itemgetname) | Item name from the item list, `""` for an unknown code. |
| [Item.GetKindA](LuaAPI-Items#itemgetkinda) | The `KindA` value of the item in the item list (`0` for an unknown code). |
| [Item.GetKindB](LuaAPI-Items#itemgetkindb) | The `KindB` value of the item in the item list (`0` for an unknown code). |
| [Item.GetSize](LuaAPI-Items#itemgetsize) | Two values: width and height in inventory cells (`0, 0` for an unknown code). |
| [Item.IsSocket](LuaAPI-Items#itemissocket) | `true` if the item is a socket item. |
| [Item.IsExcSocketAccessory](LuaAPI-Items#itemisexcsocketaccessory) | `true` if the item is a socket pendant or ring. |
| [Item.IsElemental](LuaAPI-Items#itemiselemental) | `true` if the item is a pentagram or an errtel (elemental items). |
| [Item.IsPentagram](LuaAPI-Items#itemispentagram) | `true` if the pentagram system knows this code as a pentagram item. |
| [Item.IsMasterPentagram](LuaAPI-Items#itemismasterpentagram) | `true` if the item is a pentagram with mastery. |
| [Item.IsPentagramJewel](LuaAPI-Items#itemispentagramjewel) | `true` if the item is an errtel (pentagram jewel). |
| [Item.IsMasterPentagramJewel](LuaAPI-Items#itemismasterpentagramjewel) | `true` if the item is an errtel with mastery. |
| [Item.GetMaxStack](LuaAPI-Items#itemgetmaxstack) | Maximum stack size (0 = not stackable). |
| [Item.RandomAncientOption](LuaAPI-Items#itemrandomancientoption) | A random ancient option value for this item, to use as `Ancient` when creating it (0 = the item has no set). |
| [Item.RandomLevel](LuaAPI-Items#itemrandomlevel) | Random level in [min, max]. |
| [Item.GetGroundItem](LuaAPI-Items#itemgetgrounditem) | Item on the ground of a map; the table also has `X` and `Y`. |
| [Buff.Add](LuaAPI-Items#buffadd) | Adds a buff for `seconds` seconds. |
| [Buff.AddItem](LuaAPI-Items#buffadditem) | Adds the buff of an item (potions, scrolls ...) for `seconds` seconds. |
| [Buff.AddCashShop](LuaAPI-Items#buffaddcashshop) | Adds the buff of a cash shop item. |
| [Buff.Remove](LuaAPI-Items#buffremove) | Removes a buff. |
| [Buff.Has](LuaAPI-Items#buffhas) | `true` if the buff is active on the character or monster. |
| [Buff.Clear](LuaAPI-Items#buffclear) | Removes the combat buffs; `all = true`: cash shop buffs too. |

## Database (3)

| Function | What it does |
|---|---|
| [DB.Query](LuaAPI-Database#dbquery) | Sends a query that returns rows. |
| [DB.Execute](LuaAPI-Database#dbexecute) | Runs an INSERT / UPDATE / DELETE in the background. |
| [DB.Escape](LuaAPI-Database#dbescape) | Returns `text` with the special characters escaped, ready to be put between quotes (`'...'`) in SQL. |

## Files (5)

| Function | What it does |
|---|---|
| [File.Exists](LuaAPI-Config-Files#fileexists) | `true` if the file exists. |
| [File.ReadText](LuaAPI-Config-Files#filereadtext) | Table of lines: `{ "line 1", "line 2", ... |
| [File.ReadIni](LuaAPI-Config-Files#filereadini) | Returns `{ [Section] = { Key = "Value" } }`. |
| [File.ReadXml](LuaAPI-Config-Files#filereadxml) | Returns the root tag as: |
| [LoadScript](LuaAPI-Config-Files#loadscript) | Runs a Lua file every time it is called (path rules as above). |

## Lua library (47)

| Function | What it does |
|---|---|
| [Helpers.MakeItemId](LuaAPI-Library#helpersmakeitemid) | Builds an item code from its group and its index inside the group (`group * 512 + index`). |
| [Helpers.GetItemType](LuaAPI-Library#helpersgetitemtype) | Returns the group of an item code (`math.floor(itemCode / 512)`). |
| [Helpers.GetItemIndex](LuaAPI-Library#helpersgetitemindex) | Returns the index of an item code inside its group (`itemCode % 512`). |
| [Helpers.RGB](LuaAPI-Library#helpersrgb) | Returns a colour value: `r + g * 256 + b * 65536`. |
| [Coin.IsValidType](LuaAPI-Library#coinisvalidtype) | `true` if `coinType` is 0, 1, 2 or 3. |
| [Coin.GetName](LuaAPI-Library#coingetname) | Returns `"Zen"`, `"WCoin"`, `"Goblin Point"` or `"Ruud"`, and `""` for an unknown type. |
| [Coin.GetByType](LuaAPI-Library#coingetbytype) | Returns how much of that currency the character has. |
| [Coin.Check](LuaAPI-Library#coincheck) | `true` if the character has at least `amount`. |
| [Coin.Charge](LuaAPI-Library#coincharge) | Takes `amount` if the character has enough. |
| [Coin.Give](LuaAPI-Library#coingive) | Gives `amount`. |
| [ActionTick.Set](LuaAPI-Library#actiontickset) | Stores a value in slot 0, 1 or 2 of the character (name up to 15 characters). |
| [ActionTick.Get](LuaAPI-Library#actiontickget) | Returns the stored value, 0 if nothing is stored. |
| [ActionTick.GetName](LuaAPI-Library#actiontickgetname) | Returns the stored name, `""` if nothing is stored. |
| [ActionTick.Clear](LuaAPI-Library#actiontickclear) | Empties the slot. |
| [Scheduler.LoadFromXML](LuaAPI-Library#schedulerloadfromxml) | Loads the schedule (path like `File.ReadXml`). |
| [Scheduler.GetEventCount](LuaAPI-Library#schedulergeteventcount) | Number of `Event` lines loaded. |
| [Scheduler.HasSecondPrecisionEvents](LuaAPI-Library#schedulerhassecondprecisionevents) | `true` if a `Start` line uses `Second` (the schedule is then checked every second instead of once per minute). |
| [Scheduler.GetEventName](LuaAPI-Library#schedulergeteventname) | Returns the `Name` of the event, `""` if no event has this type. |
| [Scheduler.CheckEventNotices](LuaAPI-Library#schedulercheckeventnotices) | Events whose start is exactly `NoticePeriod` seconds away now: `{ { type = ..., secondsRemaining = ... |
| [Scheduler.CheckEventStarts](LuaAPI-Library#schedulercheckeventstarts) | Events starting now that are not active yet: `{ type, ... |
| [Scheduler.CheckEventEnds](LuaAPI-Library#schedulercheckeventends) | Active events whose `Duration` has passed: `{ type, ... |
| [Scheduler.IsEventActive](LuaAPI-Library#scheduleriseventactive) | `true` between the start and the end of the event. |
| [Scheduler.GetElapsedTime](LuaAPI-Library#schedulergetelapsedtime) | Seconds since the start, `-1` if the event is not active. |
| [Scheduler.GetRemainingTime](LuaAPI-Library#schedulergetremainingtime) | Seconds until the end, `-1` if the event is not active or has no `Duration`. |
| [Scheduler.GetProgress](LuaAPI-Library#schedulergetprogress) | 0..100 (percent of `Duration` already passed), `-1` if the event is not active or has no `Duration`. |
| [Scheduler.StopEvent](LuaAPI-Library#schedulerstopevent) | Ends an active event now and sends `onScheduleEnd` to the modules. |
| [EventMonsterTracker.SpawnAndRegister](LuaAPI-Library#eventmonstertrackerspawnandregister) | Spawns one monster at a random point of the area `x1, y1` .. |
| [EventMonsterTracker.SpawnWaveAndRegister](LuaAPI-Library#eventmonstertrackerspawnwaveandregister) | Spawns `count` monsters (up to 500), each at a random point of the area, and tracks them. |
| [EventMonsterTracker.Register](LuaAPI-Library#eventmonstertrackerregister) | Tracks a monster you spawned yourself. |
| [EventMonsterTracker.RegisterNPC](LuaAPI-Library#eventmonstertrackerregisternpc) | Same as `Register` with `type` = `OBJECT_TYPE_NPC`. |
| [EventMonsterTracker.Unregister](LuaAPI-Library#eventmonstertrackerunregister) | Stops tracking the object (does not remove it). |
| [EventMonsterTracker.IsTracked](LuaAPI-Library#eventmonstertrackeristracked) | `true` if the object is tracked for this event. |
| [EventMonsterTracker.GetObjectInfo](LuaAPI-Library#eventmonstertrackergetobjectinfo) | Returns `{ class = ..., type = ... |
| [EventMonsterTracker.GetMonsterClass](LuaAPI-Library#eventmonstertrackergetmonsterclass) | Returns the registered class, `-1` if the object is not tracked. |
| [EventMonsterTracker.GetMonsters](LuaAPI-Library#eventmonstertrackergetmonsters) | Returns the list of tracked indexes of the event, optionally only monsters or only NPCs. |
| [EventMonsterTracker.GetCount](LuaAPI-Library#eventmonstertrackergetcount) | Number of tracked objects of the event (with the same filter as `GetMonsters`). |
| [EventMonsterTracker.CleanupEvent](LuaAPI-Library#eventmonstertrackercleanupevent) | Deletes the tracked objects that still exist (`Monster.Delete`) and stops tracking them. |
| [EventMonsterTracker.CleanupMonsters](LuaAPI-Library#eventmonstertrackercleanupmonsters) | Same as `CleanupEvent(eventType, OBJECT_TYPE_MONSTER)`: removes the monsters, keeps the NPCs. |
| [EventMonsterTracker.CleanupNPCs](LuaAPI-Library#eventmonstertrackercleanupnpcs) | Same as `CleanupEvent(eventType, OBJECT_TYPE_NPC)`: removes the NPCs, keeps the monsters. |
| [EventMonsterTracker.CleanupDead](LuaAPI-Library#eventmonstertrackercleanupdead) | Stops tracking the objects that died or disappeared (removes nothing). |
| [EventMonsterTracker.GetActiveEvents](LuaAPI-Library#eventmonstertrackergetactiveevents) | List of the events that still have tracked objects. |
| [EventMonsterTracker.ClearAll](LuaAPI-Library#eventmonstertrackerclearall) | Forgets every event (removes nothing). |
| [OptionBonus.Set](LuaAPI-Library#optionbonusset) | Sets the bonuses of `source` (any name, usually the module name). |
| [OptionBonus.Get](LuaAPI-Library#optionbonusget) | Returns a copy of the bonuses of `source`, `{}` if it has none. |
| [Player.GetObject](LuaAPI-Library#playergetobject) | Returns the object of the character, `nil` if `aIndex` is not an online character. |
| [Player.GetObjectByName](LuaAPI-Library#playergetobjectbyname) | Same as `Player.GetObject`, found by character name. |
| [Player.IsObjectValid](LuaAPI-Library#playerisobjectvalid) | `true` while the object still points to the same character in game. |

## Timers (9)

| Function | What it does |
|---|---|
| [Timer.Create](LuaAPI-Timers#timercreate) | Runs the function once after `seconds`, then the timer is removed. |
| [Timer.CreateRepeating](LuaAPI-Timers#timercreaterepeating) | Runs the function every `seconds` until the timer is removed. |
| [Timer.RepeatNTimes](LuaAPI-Timers#timerrepeatntimes) | Runs the function every `seconds`, `times` times (`n` = 1..times), then the timer is removed. |
| [Timer.Remove](LuaAPI-Timers#timerremove) | Removes the timer. |
| [Timer.Exists](LuaAPI-Timers#timerexists) | `true` if the timer still exists (paused timers included). |
| [Timer.GetRemaining](LuaAPI-Timers#timergetremaining) | Seconds until the next run, 0 if the timer does not exist. |
| [Timer.Stop](LuaAPI-Timers#timerstop) | Pauses the timer (it keeps its remaining time). |
| [Timer.Start](LuaAPI-Timers#timerstart) | Resumes a paused timer. |
| [Timer.IsActive](LuaAPI-Timers#timerisactive) | `true` if the timer exists and is not paused. |

## Module system (2)

| Function | What it does |
|---|---|
| [BridgeFunctionAttach](LuaAPI-Modules#bridgefunctionattach) | Attaches the global function named `functionName` to a module event (`"OnCharacterEntry"`, `"OnItemDrop"` ...). |
| [BridgeDispatch](LuaAPI-Modules#bridgedispatch) | Runs the functions attached to `event` (the global event name, for example `"onItemDrop"`) with the given arguments, each one isolated from errors. |

---
Next: [Folder structure](LuaAPI-Folder-Structure)
