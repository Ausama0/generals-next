<p align="center"><img src="images/logo.png" width="260" alt="Generals Next logo"></p>

# Generals Next

A free fan-made mod for **Command & Conquer: Generals – Zero Hour**, with its own build of the game engine for **Windows and Mac**:
seven game modes, zombies, ships and sea maps, matches for up to 16 players, new menus and effects, ally pings, smooth 120 fps movement, a harder computer player, and online matches with a ranking.

> **Test version (0.10).** It has mostly been tried on one Mac. The Windows version is made from the same code, but nobody has
> played 0.10 on a PC yet. Please report what goes wrong under **Issues**.

**[Download the newest version](../../releases)**

**Everybody in a match needs 0.10.** It cannot play together with older versions.
**You have 0.7, 0.7.1, 0.8 or 0.9?** The game offers 0.10 by itself: choose **Update now** in the main menu.
From 0.7 on the game finds new versions by itself and gets them when you say so. If you have 0.6 or older, download this version by hand one more time.

![Main menu](images/main-menu.jpg)

## You need your own Zero Hour
None of the original game is included. You need a copy of Zero Hour that you own (Steam, EA app or disc).
Your original game is not copied or changed; the Mac version only adds one small file, `generalsx.big`, beside it.

## Install on Windows
Needs Windows 10 or 11, 64-bit, with Zero Hour installed.

1. Download **`Generals-Next-Windows.zip`** from the [newest version](../../releases).
2. Right-click the zip and choose **Extract All**. Any folder is fine.
3. Double-click **Play Generals Next**.

It finds Zero Hour by itself. If it cannot, it asks for the folder once: the one with the file `INIZH.big` in it.
**Play in a window** starts it in a window.

**To update:** the game shows a new version in the main menu; choose **Update now**, then **Restart to finish**. Nothing is downloaded before you say so, and if a new version
does not start, the old one comes back. From 0.6 or older, delete the old folder and use the new one. Your settings and saved games are kept.

<img src="images/update-panel.png" width="480" alt="The update panel">

Windows may warn about an unknown program, because this one is not signed, and again after an update. If you trust it, choose **More info**, then **Run anyway**.

## Install on a Mac
Needs a Mac with an Apple chip (M1 or newer) and macOS 27.

1. Zero Hour is a Windows game, so copy its folder from a PC first. In the Steam version everything is in one folder,
   `Command & Conquer Generals - Zero Hour`. From a disc or the EA app, also copy the folder of the first game, Generals, and put
   both beside each other.
2. Download **`Generals-Next-Mac.zip`** from the [newest version](../../releases) and open it.
3. Drag **Generals Next** into Applications and open it. It asks for the Zero Hour folder once.
   It updates itself in the same way as on Windows, see above. From 0.6 or older, let the new one replace the old one.

The first time, macOS blocks the app, because it is not signed. If you trust it, open **System Settings > Privacy & Security**,
scroll down and choose **Open Anyway**.

## Install on an Android phone (first test version)
Needs a phone or tablet with Android 9 or newer and a 64-bit chip, about 4 GB of free space, and a computer with your Zero Hour on it.
This is the first public test of the phone version: it has only been tried in an emulator, not on a real phone, so speed and heat are unknown.

**The phone app is still 0.9.** It cannot play online or on a local network with players of 0.10; matches against the computer work as before. A 0.10 phone version follows.

1. On the phone, download **`Generals-Next-Android.apk`** from the [newest version](../../releases) and open it. Android asks once
   whether you allow installing from this source, because the app is not from a store.
2. Start **Generals Next**. It shows an address and a code of six digits.
3. On the computer, in the same Wi-Fi, open that address in a browser, enter the code and choose your Zero Hour folder.
   The files go straight from the computer to the phone, not over the internet.
4. Tap **PLAY** on the phone.

It does not update itself yet: for a new version, download the new file and install it over the old one.

## Play online
1. Choose **Online** in the main menu, then **Sign in**. Your browser opens to sign in with Discord or Steam. The game never sees your password.
2. At the end the page shows a short code: type it into the game.
3. Pick a player name. Then choose **Custom game** to open a room or join one, or **Quick game** (Classic or Chaos) to be matched with somebody, or **Ranked** to play for points, 1 against 1 or 2 against 2. **Friends** (or `F2`) adds friends by name, invites them and sends messages.
4. If a direct connection does not work, the host can set **Connection** to **Server** in the room. Orders then arrive a little later.
5. If your connection drops during a match, you have three minutes to come back. Others can watch a running match, one minute behind; the host can switch that off.

- Everybody needs the **same version** of Generals Next. Other mods inside the Zero Hour folder can stop players from finding each other.
- **Play only with people you know.** Players connect directly unless the host has chosen Server, so others can find out your internet address, and the
  network code has not had a full security check. **Quick game** and **Ranked** bring you together with a player you do not know, so this goes for them too.
- The server is a small test server and may be switched off or emptied at any time. It keeps your player name, the account number
  Discord or Steam has for you, your rank, your friends and blocks, private messages for 30 days, replays you share with a code for 30 days, and reports about a player with their last lines of chat for 180 days. No email address,
  no password. **My account** (under **Online**) opens a page in your browser that deletes all of it at once.
- **Ranked is public:** a web page that everybody can open shows the names and tiers of the best 100 players of each ladder. Inside the game, other players also see your wins and losses. The server keeps ranked results
  for a year and the recording of each ranked match for 30 days. Deleting your account takes you off the list.
- This has nothing to do with Generals Online or GenTool. Do not use them together with it.

## What it adds
**Seven modes**, for skirmish, local network and online rooms:

| Mode | Players | What it is about |
|---|---|---|
| **Classic** | 2 to 16 | Zero Hour as you know it: destroy every enemy. |
| **Chaos** | 2 to 10 | No general's powers. Pick one of three augments at the start and with every level, up to seven. There are more than 90. |
| **Capture the Flag** | 2 to 6 | Two teams, five flags. Hold three of them for three minutes. |
| **Mid King** | 2 to 5 | Everyone alone. Break the defences of the castle in the middle, take it and hold it for 30 seconds. |
| **Horde Survival** | 1 to 4 | Together against 20 waves in about 30 minutes, on four difficulty levels, and on without end if you like. Every fifth wave is a special round with its own boss or heroes. Take outposts, pick rewards, call the next wave early for more money. |
| **Horde Zombies** | 1 to 4 | One dark night of 20 waves behind a wall, as the Survivors, with one of five roles. Share People and Materials, bring light, and keep the Refuge alive until dawn. |
| **NEXT** | 2 to 16 | New units and maps on top of Classic. With **Naval Forces** on: shipyards, 19 ships, sea oil rigs and sea maps. |

![Mode cards](images/modes.jpg)

### Naval Forces
![A fleet at sea](images/sea-fleet.jpg)

| | |
|---|---|
| ![A carrier launching aircraft](images/sea-carrier.jpg) | **Aircraft carrier.** It builds jets, starts them from its deck and takes them back. |
| ![A submarine](images/sea-submarine.jpg) | **Submarines and disguises.** A Chinese submarine torpedoes a freighter, which is a GLA missile ship in disguise. |
| ![A landing on a beach](images/sea-landing.jpg) | **Landings.** Hovercraft carry tanks and soldiers to a beach. |
| ![A shipyard](images/sea-shipyard.jpg) | **Shipyards.** Each side has its own. China’s has just finished a corvette. |
| ![An oil rig](images/sea-oil-rig.jpg) | **Sea oil rigs.** Capture one from a boat and it pays like an oil derrick. |

**Up to 16 players** in one match, and 48 maps of our own.

### Everywhere
These four pictures are from an earlier version; the menus look different now.

| | |
|---|---|
| ![Ping wheel](images/ping-wheel.jpg) | **Ally pings.** Hold the key left of `1` and move the mouse: danger, attack, need help and more. |
| ![Force start](images/countdown.jpg) | **New rooms.** Force start with a countdown, and optional Pro Rules with weaker superweapons. |
| ![Esc menu](images/esc-menu-logo.jpg) | **New menus** everywhere, and nothing stretched on ultrawide screens. |
| ![Victory](images/match-victory.jpg) | **Clearer matches.** Shortcut letters on the buttons, an overview while you hold `Tab`, and a full table with chat after the match. |

- Units move smoothly in every picture, at up to 120 a second.

**New in 0.10**
- New light, ground, water and effects: real shadows, fires that light what is around them, and explosions drawn anew. Options turns it off.
- Finer models for the units of all three armies, as strong as before.
- Horde Zombies is made anew: the Survivors with units and buildings of their own, a night that is almost black, new enemies, and two maps where a base falls and all move on in buses.
- Horde Survival: no pauses, special rounds and new bosses.

**New in 0.9**
- Horde Zombies, a seventh mode: one night of about an hour behind a wall, 20 waves, four bosses, five night maps.
- Horde Survival: people to rescue, outposts, enemy camps, rewards to pick, waves with a theme, new bosses, the level Brutal and six new maps.
- Chaos and the ships are balanced again, and the menus are easier to read.
- A short silence of the server no longer ends an online match for everyone.

**New in 0.8**
- Ranked matches, 1 against 1 and 2 against 2, with points, ten tiers and seasons of three months.
- Damaged ships are repaired at a shipyard, and the prices and strength of all ships were settled.
- Computer players build fleets and fight at sea, differently on every level.
- Chaos: one tier for all players in every round, and no card is offered twice.
- New pictures in the menus.

**New in 0.7**
- NEXT, a new mode, with ships for all three sides: an aircraft carrier, submarines, hovercraft that land tanks, ships in disguise.
- 23 maps for it, for 2 to 16 players.
- New water, with foam at the shore and wakes behind the ships. The classic water is still there, in Options.
- The game updates itself.

The full list is with the [newest version](../../releases).

**Also in it**
- New explosions, smoke, fire and shots. The original effects are still there: choose Classic in Options.
- Options sorted into pages, with three presets.
- Control groups, idle builders and idle factories on the screen. Hold `Shift` to see where units go.
- Doom enemy, a computer player above Hard.
- Come back into an online match, watch a running one, and share replays with a code. Replays can be paused, sped up and moved to any time.
- Better voting when a player's connection drops.
- China's horde bonus also counts soldiers inside bunkers and transports.
- The bug fixes of Community Patch 2.

## Remove it
Delete the folder (Windows) or move the app to the Trash (Mac). Settings, saves and replays are shared with the original game.

## Thanks and licences
- Engine: [GeneralsX](https://github.com/fbraz3/GeneralsX), built on the work of [TheSuperHackers](https://github.com/TheSuperHackers) and the
  source code released by Electronic Arts. GPL 3 with EA's additional terms, see [LICENSE.md](LICENSE.md). **This is a changed version, not the original.**
- [Community Patch 2](https://github.com/TheSuperHackers/GeneralsGamePatch2) by TheSuperHackers, GPL 3. Some of its files are changed here.
- [Control Bar Pro and Control Bar HD](https://github.com/TheSuperHackers/GeneralsControlBar) by FAS and xezon, MIT licence.
- Zombie bodies, changed for this mod: "Zombie" by Pixelhouse, "Thin Zombie" by Rosswet Mobile and "Night demon" by nubux, all [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
  Thanks also to Lucian Pavel, EmoPreben, sandsound, tigertowel, HorrorGameMaker.com and NewDLC for theirs, and to AuraVoice, bitetti, Mariel Carmona Varo and Ferk for sounds.
- The original models and art of Zero Hour belong to Electronic Arts. The refined units are our reworked versions of them.
- The music of Horde Zombies is by another maker; the credit follows.
- The licences of all other parts are in the folder `Licences` of each download.
- **Source code:** `Generals-Next-engine-source.zip`, beside the downloads of each version, is the engine code both programs were made from.

Generals Next is an unofficial fan project. It is not made, supported or approved by Electronic Arts. Command & Conquer, Generals and
Zero Hour are trademarks of Electronic Arts Inc. The software comes without any warranty.
