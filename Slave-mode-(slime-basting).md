# Slave mode (slime blasting)

## [Demo (without Viramate)](https://www.youtube.com/watch?v=GKHdazIbK_8)

The [final version](https://www.youtube.com/watch?v=9EIDg5WM1VU) of Zooey is slightly faster than featured in this demo, as it refreshes both the slave and main account pages at the same time.

Viramate is also supported and will make the runs slightly faster thanks to the skill hotkeys feature it provides. (You can enable Viramate skill and summon hotkeys with Zooey by setting the paramter `UseViramate` to true in the `ZooeyBot.ini` file)

## Why slime blasting?

Slime blasting is the most time efficient way to rank up and level up in Granblue Fantasy, either involving four people to spread the AP cost outside of half AP events, or just two people during half AP events. For instance, it is possible to level up a character to rank 100 in around 8 hours with this method. Players tend to favour slime blasting with only two people during half AP events as you end up compensating for the AP potions used with the drops, and mainly because it is much faster to do so since you do not have to wait for 3 other people to press the "Ready" button. The most important thing when slime-blasting is to try and minimize the time spent outside of the raid battle (setting the quest, waiting for the result page, waiting for other people to be ready). Some people even leave their crew during half AP events to create a new crew, just for the sake of having RP crew buffs active.

## Getting started 

### Prerequisites

The slave mode feature requires you to use two different accounts: one "slave" account which will host the co-op quest of your choice and pay for all the AP cost, and your main account which will tag along. In case you did not know, using another Chrome user profile allows you to use simultaneously two different accounts on the same computer. More or how to do so in the line right below!

Besides, the **zooey-bot-slave-extension** has to be installed too. Please refer to [this documentation section](https://github.com/Masuzu/ZooeyBot/wiki/Setup-and-installation#installing-the-zooey-bot-chrome-extension) for details.

Edit your `ZooeyBot.ini` file and set to true the configuration parameter `Active` under the `SlaveMode` section. Disable the event and trial battle modes if one of those modes was activated, by setting to false their activation parameter.


### Define the combat behaviour of your slave and main account

By default, both accounts will auto attack to death their foes, which is not very convenient on some stages such as the slime one (H3-1). You can define the combat behaviour of the main account by providing a path to the Lua script to use (configuration file parameter `MainAccountLuaScript`) and of the slave account by updating the configuration parameter `SlaveAccountLuaScript`. Note that all the paths are relative to the location of the `ZooeyBot.exe` executable file.

An example for slime blasting with two sword masters is provided as an example in `Scripts/slime_blasting_sword_master.lua`. This script simply tells your main character (assuming it is a sword master) to use his first skill and end the current turn.

See [Scripting Zooey with Lua](https://github.com/Masuzu/ZooeyBot/wiki/Lua-scripts) for more details.

### Getting down to business

Some preliminary steps: make sure to use any item and buff you would like beforehand, then select the co-op quest of your choice on the slave account and select the party and summon to use, both on the slave and main accounts. After the initialization phase, Zooey will automatically repeat that same quest until the room closes.

Your screen layout should look like this before starting Zooey Bot:
![](http://i.imgur.com/ubYle1K.png)

**May 2019 update**: make sure that the Zooey Bot slave extension is installed for a _different_ Chrome user profile. You should not have both the Zooey Bot Slave extension and Zooey Bot (regular) extension installed at the same time for a same Chrome user profile (the picture above is a bit outdated, but take heed of this very important point!).

Once you made sure that you are ready to go AFK and let Zooey slime/farm for you:

1. **Close all the Chrome DevTools windows**
2. Run `ZooeyBot.exe`
3. Select the Chrome window where you run your slave account, press F12 to open the Chrome DevTools window and start the Zooey bot slave extension on this same Chrome window. **Make sure that the Chrome DevTools window does not mask the game screen before starting the extension.**
4. Select the Chrome window where you run your main account, press F12 to open the Chrome DevTools window and start the Zooey bot extension on this Chrome window. **Make sure that the Chrome DevTools window does not mask the game screen before starting the extension.**
5. Press ENTER to initiate the calibration of Zooey bot then follow the instructions displayed in the console window.

Please pay especially attention to this initialization step:
![](https://i.imgur.com/GmEYxui.png)

6. Once you are done, press ENTER a second time to have Zooey take over!

It may look a bit long at first but once you get the hang of it, it will be a breeze.

### Other remarks

We already mentioned this earlier, but let's stress it again! Make sure that the Zooey Bot slave extension is installed for a _different _Chrome user profile. You should not have both the Zooey Bot Slave extension and Zooey Bot (regular) extension installed at the same time for a same Chrome user profile.

If the slave window is stuck quite often while loading the result page, forcing Zooey to refresh the page, consider increasing the delay after dealing the final blow.

If you run into page reloads with `Abnormal wait time, refreshing the page` messages too often, consider this [issue](https://github.com/Masuzu/ZooeyBot/issues/996).