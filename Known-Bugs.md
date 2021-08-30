Here is a list of known reproducible* bugs in DoomWare:  
* After the boss battle ends, the next game will be Deathmatch, regardless if the server was originally configured as Team Deathmatch. Therefore, the boss battle wacky modifier is disabled during team play.
* When playing with Teams, some small text saying the number of allies and enemies appears on the bottom of the screen, which blocks the view of the 
wacky modifier text and/or the round timer. This text is built into Zandronum and there is no way to hide it in 3.0. In Zandronum 3.1, it is possible.
* The score shown at the end of the game is completely unrelated to each player's actual DoomWare score. There is sadly no way to modify the number of frags a player has in Zandronum 3.0. It is possible in 3.1 via `SetPlayerScore`.
* The platforms on Reach the End (Void) don't reset on round end, due to being unable to modify heights with (or disable) `Floor_Waggle`.
<br>

\* There is the occasional random bug that can occur which I have no control over or an easy way to track down. I usually just describe these as Zandronum Jank:tm:. This includes but is not limited to:
* Players taking a bit too long to teleport to an arena
* The game detecting which weapon the player is equipping incorrectly
* Sections of the map with custom skyboxes bleeding and showing the normal skybox. [Although this is supposedly fixed in the next Zandronum build](https://zandronum.com/tracker/view.php?id=2515).

Among others