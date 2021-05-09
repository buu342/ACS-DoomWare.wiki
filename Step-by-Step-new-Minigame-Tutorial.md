## Prerequisite knowledge
* As explained before, it is expected that you have a strong understanding of [ACS](https://zdoom.org/wiki/ACS), and preferably [DECORATE](https://zdoom.org/wiki/DECORATE) if you intend on doing something more complex.
* Familiarize yourself with the list of macros and global variables at the very top of the code. These will come in handy.
* Having the [DoomWare API](DoomWare-API) open on a separate page helps.

## How a minigame works
DoomWare uses three main "threads" to handle the game logic. These threads are essentially three ACS main scripts which are always running in the background:
* A purely CLIENTSIDE script, which handles the actual drawing of HUD elements. You will probably never need to touch these.
* A CLIENT script, which runs an individual copy for each player, where said player is the activator of the script. These scripts are best used for things which are going to affect a player individually.
* A SERVER script, which has no activator and typically handles things which affect all players and/or the map.

When a minigame starts, every player in the game is placed in a global array called `player_midround[]`. Players have two ways of winning minigames, either they:
1. Are moved from the `player_midround[]` array to the `player_wonround[]`.
2. They're inside the `player_midround[]` when the global variable `round_winifmid` is set to true.

Similarly, a player will lose the game if they:
1. Are inside the `player_lostround[]` array.
2. They're inside the `player_midround[]` when the global variable `round_winifmid` is set to **false** (which it is by default).

In order to make your life easier, the functions `Player_Win()` and `Player_Lose()` exist to move people between the arrays. For more information on their arguments, check the [DoomWare API](DoomWare-API) page.

:warning: Remember, every player is running their own copy of the CLIENT script. This means that, if you need to your CLIENT script to call another, make sure you use `ACS_ExecuteAlways`! On the SERVER script, you can use `ACS_Execute` like normal.

## Steps to take before making a new minigame

## Basic minigame script

## Teleporting players

## Timers

## Observers

## Wacky Mods

## Cleaning up after a minigame ends

## 10 Commandments for good minigame design
These are Buu342's rules when making minigames for DoomWare. You don't need to follow them, but I would recommend you trust my personal experience with playtesting this WAD with many people over the course of its 5+ year development.
1. Ensure your games work for both OpenGL and Software renderers. Avoid minigames where a person is required to look straight up or down.
2. Everyone should have an equal chance at winning a minigame.
3. Avoid minigames where only one person can win, as this will make it harder for people to catch up if they're behind on points.
4. Similar to above, avoid minigames which split players into teams, because it puts players in the awkward position of being forced to help the player in first place.
5. Minigame instructions should be 7 words or less. If a special key bind is required, make that part of the secondary instruction and **color code the bind**. 
6. Avoid requiring special binds (such as crouching or secondary fire) as most players don't have these bound. Stick to games which require movement keys, shoot, jump, or use.
7. Avoid multi-instruction minigames. Make the game only require one very specific action from the player to win. Goes hand in hand with commandment **5**.
8. Avoid games which require pre-requisite knowledge to beat. Everything should be as self-contained as possible.
9. Color blind people exist! As do deaf people! If your game requires colors, at least try to make it possible for people with red-green color blindness (Deuteranopia and Deuteranomaly) which affects 8% of males. Use [this tool](https://www.color-blindness.com/coblis-color-blindness-simulator/) to help you out. For minigames with sound cues, make sure some visual cue exists as well (also side note, many competitive players don't play with music).
10. Personal preference, but minigames which allow you to see and interact with other playes (as opposed to just looking at a GUI) are much more interesting.