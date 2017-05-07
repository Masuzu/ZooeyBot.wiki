# Basic mode - story quests, free quests and special quests automated farming

## Demos

[Story quests and Angel Halo](https://www.youtube.com/watch?v=6U0AdTji1tA)

[Free quests - Guild War character material farming](https://www.youtube.com/watch?v=bX8HezteFAg)

[Extreme Trials - to be uploaded](#)

## Getting started

### General configuration

This is the mode by default when you set the parameters `SlaveMode.Active`, `EventMode.Enabled` and `Debug.TrialBattleMode` to false. With this mode, Zooey can either farm favorite or special quests. Zooey will refill AP when needed and repeat the same quest after each clear without any manual intervention.

Zooey will try to select the summons among the list defined by the parameter `PreferredSummons` (summon names are not case-sensitive. If you use the japanese language settings, make sure to write the summon names in katakana). If none of the preferred summon was found, a random summon in the summon tab `DefaultSummonAttributeTab` will be selected instead.

### Let's start!

After launching ZooeyBot.exe and starting the Chrome extension, start by navigating to the [Quest page](http://game.granbluefantasy.jp/#quest). If you are already on this page, simply refresh the page to trigger Zooey's calibration.

You will then be asked to navigate to either the special quests or favourite quests page. As soon as you select a quest, Zooey will take over.

Please note that you must have enough AP to host the quest for the first time, before Zooey enters the autopilot mode.

You can override the default combat behaviour to use skills and summons via Lua scripts, by updating the parameter `LuaScript`. More information about scripting Zooey with Lua scripts can be found [here](Scripting Zooey with Lua).

### Nightmare mode timer window

With the Basic mode, Zooey will display a countdown timer whenever a Nightmare mode appears, with the remaining time before it closes. You can set the position of the timer window with the parameters `CountdownTimerHorizontalPosition` and `CountdownTimerVericalPosition`.

