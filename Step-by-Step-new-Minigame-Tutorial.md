## Prerequisite knowledge

## How a minigame works

## Teleporting players

## Timers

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
9. Color blind people exist! As do deaf people! If your game requires colors, at least try to make it possible for people with red-green color blindness (Deuteranopia and Deuteranomaly) which is the most common kind (use [this tool](https://www.color-blindness.com/coblis-color-blindness-simulator/) to help you out). For minigames with sound cues, make sure some visual cue exists as well (also side note, many competitive players don't play with music).
10. Personal preference, but minigames which allow you to see and interact with other playes (as opposed to just looking at a GUI) are much more interesting.