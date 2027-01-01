# 🥕 CarrotClient

A client for **Luanti** and **Mineclonia**, made by **Redlinefarmer**.
CarrotClient is a fork of **DevClient**, which builds on Lunarchy and CloakV4.

sorry it don't show the unzip file and everything inside so just extract the file and there should be a folder that shows CarrotClient.
btw don't mind the logo its made for the farming side of them client.
Find a problem make an issue also any ideas make a issue i might just make it and put it in.

## What makes it different

- Its own name, logo, menu header, loading bar and carrot field background.
- Yellow outlines on the main menu buttons.
- An **autofarm** bot that harvests crops and replants them.
- Most PvP modules removed.
- TuxBuilder removed and the world tools updated. The code behind the world tools are guerria

## Features

Press **F8** to open the cheat menu.

| Area | Examples |
| --- | --- |
| Farming | autofarm (wheat, carrots, potatoes, beetroot) |
| Combat | killaura, autoaim, autototem, tp aura, crystalavoid, AvoidAura |
| World | Scaffold, Nuke, dig and place auras |
| Movement | flight, freecam, noclip and more |
| Visuals and HUD | xray, fullbright, coordinates, inventory display |

### Using autofarm

1. Put seeds, carrots and potatoes in your hotbar.
2. Stand in a flat, open field.
3. Turn on **autofarm** under **Bots**.

**Radius** sets how far it looks. Turn **Walk** off to farm only what is within reach.

## Chat Commands

Type these in chat, starting with a dot.

### General

| Command | Description |
| --- | --- |
| `.help [all \| <command>]` | List commands or show help for one. |
| `.list_players` | List online players. |
| `.disconnect` | Exit to the main menu. |
| `.clear_chat_queue` | Clear the outgoing chat queue. |
| `.kill` | Kill yourself. |
| `.ignore add\|del\|list\|clear` | Hide chat messages from selected players. Add a player name after `add` or `del`. |
| `.lenny` | Lenny face. |
| `.show_hud_elements_advice / .hide_hud_elements_advice` | Turn HUD element help messages on or off. |

### Movement and waypoints

| Command | Description |
| --- | --- |
| `.speed <speed>` | Set your speed. |
| `.setyaw <yaw>` | Set your yaw. |
| `.setpitch <pitch>` | Set your pitch. |
| `.goto <x> <y> <z>` | Find and show a path to a position (work in progress). |
| `.poi` | Open the waypoint (POI) manager. |
| `.waypoint / .waypoints` | Pass waypoint commands on to the server. |
| `.setwarp <name>` | Save your position as a warp. |
| `.readwarp <name>` | Show a warp's coordinates. |
| `.deletewarp <name>` | Delete a warp. |
| `.listwarps` | List all warps. |
| `.warp <position or name>` | Warp to a position or saved warp. |
| `.warpandexit <position or name>` | Warp, then exit. |

### Building and digging

| Command | Description |
| --- | --- |
| `.place <X>,<Y>,<Z>` | Place the item you're holding. |
| `.dig <X>,<Y>,<Z>` | Dig a node. |
| `.break` | Turn instant break on or off. |
| `.da` | Set node names for DigAura and DigAuraSlow. |
| `.daa / .dab` | Set node names for the dig above / below auras. |
| `.pa` | Set the node name for PlaceAura. |
| `.paa / .pab` | Set node names for the place above / below auras. |
| `.pas / .padv` | Set node names for the side / diagonal place auras. |

### Schematics

| Command | Description |
| --- | --- |
| `.schembrowse / .schematics` | Open the schematic browser. |
| `.schematics_bot` | Open the browser on the Bot tab. |
| `.open_schematica` | Open the Schematic Builder window. |
| `.schembuild <name>` | Load a schematic to build. |
| `.schemresume` | Resume the last build at its saved position. |
| `.schemclear` | Clear the current build and saved job. |
| `.spos1 / .spos2` | Set the two corners of a region. |
| `.ssave` | Save the selected region. |
| `.mapart <path> [options]` | Turn a PNG into a map art schematic. |
| `.mapart_wall <path> [options]` | Turn a PNG into a wall schematic. |
| `.clear_particles` | Clear particles, such as build previews. |

### Node lists

| Command | Description |
| --- | --- |
| `.nls <list>` | Select a list. |
| `.nlshow <list> / .nlhide` | Show or hide a list. |
| `.nla [item] / .nlr [item]` | Add or remove an item. |
| `.nlc` | Clear the selected list. |
| `.nlawi / .nlrwi` | Add or remove the item you're holding. |
| `.nlapn / .nlrpn` | Add or remove the node you're pointing at. |

### Macros and combat

| Command | Description |
| --- | --- |
| `.run_macro` | Play the recorded macro. |
| `.clear_macro` | Clear the recorded macro. |
| `.encapsulate` | Box in a player with their head left free. |
| `.fasthit <multiplier>` | Set the fast-hit multiplier used by killaura. |

### FancyChat

| Command | Description |
| --- | --- |
| `.b <text>` | Send text as binary. |
| `.h <text>` | Send text as hexadecimal. |
| `.r13 <text>` | Send text in ROT13. |
| `.r <text>` | Send text reversed. |
| `.l <text>` | Send text in leetspeak. |

## Compiling
if you need help compiling it ask ai its a big help,
Compiling CarrotClient works the same as compiling other Luanti clients, such as CloakV4.
Follow the guide for your system:

- [Compiling on GNU/Linux](https://github.com/TeamAcedia/CloakV4/blob/main/doc/compiling/linux.md)
- [Compiling on Windows](https://github.com/TeamAcedia/CloakV4/blob/main/doc/compiling/windows.md)
- [Compiling on MacOS](https://github.com/TeamAcedia/CloakV4/blob/main/doc/compiling/macos.md)
- [Compiling on Android](https://github.com/TeamAcedia/CloakV4/blob/main/doc/android.md)

Where a guide downloads Luanti or CloakV4, use your CarrotClient folder instead.
The program is named `CarrotClient` (`CarrotClient.exe` on Windows).

## Client mods

Put your client-side mods in the `clientmods` folder. (you don't have to put them always in `clientmods`)

## Rules

Only use CarrotClient where cheats and bots are allowed.

## Credits

- **Redlinefarmer**: CarrotClient
- **Elja**: DevClient
- **LilacByte**: Lunarchy
- **TeamAcedia**: CloakV4
- **The Luanti developers**: the engine underneath
- Additional ideas and code: Guerria

## License

GNU LGPL. See `LICENSE.txt` and `COPYING.LESSER`. Some assets have their own authors and licenses.
