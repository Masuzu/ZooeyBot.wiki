# Frequently Asked Questions

## How to stop Zooey?

Press F1 to stop Zooey. This defaut hotkey can be configured in the file `ZooeyBot.ini` by overriding the parameter `ExitKey`.

When you use the **regular mode** or **event mode**, Zooey will stop automatically after `TODO` milliseconds are elapsed (if Zooey is in a battle when the timer is triggered, Zooey will first complete the battle before stopping), or after `MaxNumAPPotionsToUse` are consumed.

When you use the **slave mode** (aka slime blasting mode), Zooey will stop after the room closes.

## How can I configure Zooey?

All the user-defined configuration parameters of Zooey can be found in the configuration file `ZooeyBot.ini`. All you need is a text editor to open and edit this file.

## How can I make Zooey farm a story quest or free quest?

Simply clear the quest one then add it to your favourite quests. Zooey can either farm favourite quests or special quests.

## Zooey is stuck on the side scrolling scene!

Set your [Gameplay Settings](http://game.granbluefantasy.jp/#setting/game) as following:
![](https://poker-bot.azurewebsites.net/Content/Requirements/GameplaySettings.png)

## I do not want Zooey to skip animations!

Simply edit the configuration file `ZooeyBot.ini` and set the configuration parameter `SkipAnimationsOnLastBattle` to false.

## How to make Zooey use skills and summons during combat?

By default, skill and summon usage is disabled. To enable it, edit the configuration file `ZooeyBot.ini` and update the parameter `LuaScript` under the `Combat` section to path of the Lua script to use. If you provide an invalid path, the script will be ignored and Zooey will continue to use regular attacks only.

You can test your scripts using the trial battle mode (set the configuration parameter `TrialBattleMode` to true to use it, run `ZooeyBot.exe` and follow the instructions in the console window). If you script contains a syntax error, Zooey will display an error message with the line in the script and the reason for the error.

## My Lua scripts are ignored!

Make sure that you updated the relevant configuration variable:
- `LuaScript` for the regular mode and trial battle mode
- `MainAccountLuaScript` and `SlaveAccountLuaScript` for the slime blasting mode
- `EventQuestLuaScript` and `NightmareModeLuaScript` for the event mode

Script paths are relative to the location of the `ZooeyBot.exe` executable file.

## Zooey is starting not to respond after an hour

Make that your Chrome DevTools window looks like this:
![](https://i.imgur.com/SQ7gAdQ.png).
The Network menu *must* be visible and the _Capture screenshots_ option has to be disabled. Zooey will periodically clear the Network request history.

## I am getting "No response received after an abnormally long time" messages when using the slime blasting mode!

Make sure to:
1. Close all the Chrome DevTools windows
2. Run `ZooeyBot.exe`
3. Select the Chrome window where you run your slave account, press F12 to open the Chrome DevTools window and start the Zooey bot slave extension on this same Chrome window
4. Select the Chrome window where you run your main account, press F12 to open the Chrome DevTools window and start the Zooey bot extension on this Chrome window
5. Press ENTER to initiate Zooey bot calibration then follow the instructions displayed in the console window.