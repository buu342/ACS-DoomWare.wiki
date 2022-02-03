DoomWare supports the following serverside console commands for customizing your game experience:
| CVar                     | Value     |Default|Explanation|
|--------------------------|-----------|-------|-----------|
|doomware_mode             |**string** |`""` |Allows you to set a seasonal skin on the main arena. Accepted values are currently only `"halloween"`, `"christmas"`, or `""`.|
|doomware_automode         |**bool** |`true` |Automatically detect seasonal skin based on the server's clock.|
|doomware_duplicates       |**bool** |`false`|Allows for duplicate minigames to occur.|
|doomware_banlist          |**string** |`""` |Allows you to set a list of banned minigames (separated by spaces). For example, setting this to `"1 10 69"` will cause minigames with number 1, 10 and 69 to not happen. For a full list of minigame numbers, check the [Minigame List](Minigame-List) page.|
|doomware_bouncywalls      |**bool** |`true` |Allows the main arena walls to bounce people off as opposed to being just a solid wall.|
|doomware_gamestarttime    |**integer**|`5`  |Time to wait (in seconds) before starting a new game. |
|doomware_wackymods        |**bool**  |`true`|Allows for [wacky modifiers](Wacky-Modifiers-List) to occur at the start of each new game.|
|doomware_wackymodschance  |**integer** |`3` |The chance for a wacky modifier to occur at the start of a new game. Higher the number, the less chance of occurring. `0` makes it always happen.|
|doomware_wackymodsmonsters|**bool** |`true` |Are monsters also affected by Wacky Mods?|
|doomware_bossfight        |**bool** |`true` |Allows the Boss Fight wacky modifier to occur.|
|doomware_bossfightrespawn |**bool** |`true` |Allows players to respawn after a minigame in a boss fight.|
|doomware_unsafedb         |**bool** |`false`|Allows database tracking without logging in (Using ingame player names).|
|doomware_fakerandom       |**bool** |`true` |Makes the random number generation feel fairer by lying to you about how random it actually is|

</br></br>

## Pukable scripts
DoomWare also provides you with the following pukable scripts (called via the `pukename` console command):
|Script Name|Arguments|Explanation|
|-----------|---------|-----------|
|DoomWare_Console_ListPlayers|-|Lists all the players and their playernumbers|
|DoomWare_Console_AssignRole|**int** plynum<br />**int** role |Assigns a player with a given playernumber a database role with number `role`. Don't use unless you know what you're doing|
|DoomWare_Console_ForceEnd|-|Forces a game to end|