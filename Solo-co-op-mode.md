# Introduction

Use this mode to host and repeat co-op stages on your own.
Great if you are tired of:
- not being able to slime whenever you want due to not having an alt account (feel free to check the [slime-blasting mode](https://github.com/Masuzu/ZooeyBot/wiki/Slave-mode-(slime-basting)) if you do!)
- having to wait for players to join
- party poopers clearing your quests before you even get a chance to use a skill or to attack

In a similar way to the [slime-blasting mode](https://github.com/Masuzu/ZooeyBot/wiki/Slave-mode-(slime-basting)), you only have to set the configuration parameter `SoloCoOpMode.Enabled` to `true` in the configuration file `ZooeyBot.ini` to use this mode. Use the parameter `QuestId` under the `SoloCoOpMode` section to choose the co-op stage you wish to repeat and `LuaScript` to override the default combat behaviour. More information about Lua scripts can be found [here](https://github.com/Masuzu/ZooeyBot/wiki/Lua-scripts).

## [Demo](https://youtu.be/PNIYiWfRUJc)

(Zooey takes over as soon as you navigate to the co-op room lobby or refresh the lobby page)

## Getting started

After enabling this mode in the configuration file `ZooeyBot.ini`:
- create a co-op room, use all the buff items you would like **and** set the quest would like to repeat. (After the first time it is cleared, Zooey will automatically set the quest you defined with the parameter `QuestId` and repeat it until the room closes).
- start `ZooeyBot.exe`
- start the ZooeyBot extension (the default one also used in all the other modes, not the slave extension)
- navigate to the co-op room lobby (or refresh the page if you are already in the co-op lobby)

From this point, Zooey will take on and repeat the co-op stage quest that you defined. Should you run out of action points, Zooey will automatically refill your action points using either half-AP potions or full elixirs. Please check the configuration parameters `MaxNumPotionsToUse` and `UseFullElixirsFirst` under the `General` section for more control on your AP expenditure.

## Miscellaneous

You can easily get the quest ID of a co-op quest using Chrome DevTools. See below for an example:
![](https://i.imgur.com/FDlL9Gw.png)
After opening the DevTools console, search for the term `data-quest-id`.