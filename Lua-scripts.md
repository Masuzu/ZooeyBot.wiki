# Scripting Zooey with Lua

You can overwrite the behaviour of Zooey during battles using your own Lua scripts. You can find plenty of Lua tutorials online but all you will need most of the time is conditions using the standard `if then else end` pattern which exists in several other languages.

## Demo

[Demo 1 - with Viramate](https://www.youtube.com/watch?v=UJmuqbfEaM0)

[Demo 2 - without Viramate](https://www.youtube.com/watch?v=SwWNsTNXWSc)

(You can enable Viramate skill and summon hotkeys with Zooey by setting the paramter `UseViramate` to true in the `ZooeyBot.ini` file)

## [Examples](https://github.com/Masuzu/ZooeyBot/tree/master/Scripts)

Please note that these examples are given for a specific party composition and weapon grid. Make sure to test your scripts with your own party and grid!

## Referencing characters
You can reference your characters by name using the following syntax `characters["Orchid"]`. This also works with Unicode characters: you would use `characters["オーキス"]` if you were using the Japanese language settings. We will use Orchid for illustrative purposes in the other sections below.

You can also reference characters by position: `character_1` refers to the character at the first position and `character_4` to the one at the fourth position. You can't reference characters in your back row.

## Accessing characters data

| Field | Description |
| ----- | ----- |
| `characters["Orchid"].name` | will return a Unicode string, "Orchid" in this case |
| `characters["Orchid"].skill_1_available` | true if Orchid's first skill is available, false otherwise |
| `characters["Orchid"].skill_4_available` | true if Orchid's fourth skill is available, false otherwise |
| `characters["Orchid"].hp` | current HP of the character (positive integer) |
| `characters["Orchid"].max_hp` | max HP of the character (positive integer) |
| `characters["Orchid"].hp_percentage` | remaining HP percentage of the character (positive real between 0 and 100 included) |
| `characters["Orchid"].charge_gauge` | charge gauge of the character (positive integer) |
| `characters["Orchid"].is_alive` | true if Orchid is still alive, false otherwise |

### Active status effects

It is also possible to access the current list of active buffs and debuffs for each party member. Note that this list is only updated at the beginning of each turn. For instance, if you cast a party buff during turn `X`, the Lua script won't list this party buff during the turn `X`. However, if the buff lasts for more than one turn, then it will be available in the Lua script at turn `X+1`.

To check whether character_1 is under a status effect with ID this_is_a_string_id', use `character_1:HasStatusEffect("this_is_a_string_id")`. This will return a boolean which you can then use in `if` conditions. Please note that status effect IDs have to be given as strings. If an effect has ID 123456 and you want to check whether Korwa is under that effect, you have to use the following syntax:
```
if characters["Korwa"]:HasStatusEffect("123456") then
  ...
end
```
You will find on [this page](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)) a list of IDs of common status effects.

To access character_1's active buffs, use: `character_1.buffs`. This attribute is an array of objects and you can iterate over the elements in this array as follows:
```
for index, buff in pairs(character_1.buffs) do
  if buff.id == XXX then
    ...
  end
  --[[ OR you can also use instead ]]
  if buff.name == XXX then
    ...
  end
  --[[ Retrieving the number of remaining turns (or duration in seconds): ]]
  if buff.remaining_duration == 3 then
    ...
  end
  --[[ To know whether the buff is turn based or time based, use: ]]
  if buff.type == "turn" then
    ...
  end
end
```

To access character_1's active debuffs, use: `character_1.debuffs` and refer to the examples given above to iterate over the effect list and access their properties.

The following table lists the properties of status effects you can access in your Lua scripts. For a status effect:

| Field | Description |
| ----- | ----- |
| `name` | will return a Unicode string with the name of the effect |
| `id` | integer uniquely identifying the effect |
| `type` | string indicating whether the effect is turn-based or time-based |
| `remaining_duration` | integer indicating for how long the effect will still be active. Turn-based effects with a duration of 0 last forever. |

A text file named `status_effects.txt` listing the status effect IDs and their corresponding name will be created in the same folder to help you write your Scripts. Note that several status effects can share the same name but have different IDs. It is the case for [Korwa](https://xn--bck3aza1a2if6kra4ee0hf.gamewith.jp/article/show/27704) _Fils_ for instance, where each _Fil_ effect has a different ID depending on its number of stacks.

If you set the configuration parameter `RetrieveStatusEffects` under the `Combat` section to false, you won't be able to access any of the buffs or debuffs of your party members in your scripts (the buff and debuff list for each character will be empty).

Please refer to [this page](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)) to get a glimpse on other useful features related to active status effects.

## Global state of the raid

The current battle/stage index can be accessed via the variable `battle`: you can use it in multi-stage quests to perform some actions in some stage(s).

The current turn of the current battle can be retrieved via the variable `turn`. It is an integer starting from 1 and which will be incremented at each turn, or reset when the stage changes or when the battle ends.

While your support summons are known for sure when you select your party, the friend summon which is selected before starting each battle may not be fixed. You can use the variable `friend_summon_name` to get the name of the friend summon which was selected.

## Using skills

`characters["Orchid"]:UseSkill(<skill_index>)`/`character_2:UseSkill(<skill_index>)`. The skill index should be an integer number between 1 and 4 included. If you try to use a skill while it is on cooldown, the command will be ignored.

You can also customize the waiting time after using an ability with the following syntax: `characters["Orchid"]:UseSkill(<skill_index>):WithWaitTime(<wait_time_in_milliseconds>)`
Otherwise, Zooey will wait by default for `MinWaitTimeInMsAfterAbility` after using any ability.

To use a skill targetting a party member, use the following syntax: `character_2:UseSkill(2):OnPartyMember(3)`. This will order the character at position 2 to use his second skill on the party member at position 3. Please note that only skills with a single party member target are supported for now.

## Charge attack

You can enable or disable charge attacks using `EnableChargeAttack()` and `DisableChargeAttack()`.

## Using summons

`Summon(<summon index as an integer number>)`. The summon index should be an integer number between 1 and 6 included. If you try to use a summon while it is on cooldown, the command will be ignored.

## SlaveMode specific command

As you will notice, Zooey ends each turn by pressing on the attack button. When you "slime blast" with a sword master, you usually just use your main character first skill and do not attack, as just doing so is enough to clear the stage. In order to reproduce the same thing with Zooey, you can use the command `SkipAttack()` to avoid pressing the attack button.

Note that if you use `SkipAttack` at each turn, then your skill won't come off cooldown!

## Force Zooey to wait before performing the next action

For now, there is no increased wait time after your party releases a full Ougi chain and after Zooey refreshed the page. You will have to tell Zooey to wait manually, using the following syntax: `Wait(X)` where `X` is a positive integer indicating the wait time in milliseconds. Otherwise, Zooey may try to cast some skills and fail repeatedly due to trying to cast them too early after the lockout time following a full Ougi chain release.

An example of such a use can be found [here](https://github.com/Masuzu/ZooeyBot/issues/206) for instance.

## Force page refresh

You can force the page to be refreshed with the command `Refresh()`.
This can be useful to gain some precious seconds after using some skills with a long animation.

Please note that if you force a page refresh on a multi-stage quest on one of the stages preceding the final stage and that you cleared this same stage during the same turn, Zooey will be stuck. This will be addressed later on.

## Enemy status

You can reference the enemies by position using `enemy_1`, `enemy_2` and `enemy_3`. If the stage has less than 3 enemies, the missing enemies `enemy_X` will `nil`.

| Field | Description |
| ----- | ----- |
| `enemy_1.name` | will return a Unicode string|
| `enemy_1.hp` | current HP of the enemy at position 1 (positive integer)|
| `enemy_1.max_hp` | max HP of the enemy at position 1 (positive integer)|
| `enemy_1.hp_percentage` | remaining HP percentage of the enemy at position 1 (positive real number between 0 and 100 included)|
| `enemy_1.charge_diamonds` | charge diamonds of the enemy at position 1 (experimental, returns accurate values only if gravity is used, and **number of charge diamonds + 1** otherwise)|
| `enemy_1.is_alive` | true if the enemy at position 1 is still alive, false otherwise|
| `enemy_1.break_state` | true if the enemy at position 1 is in break state, false otherwise|
| `enemy_1.overdrive_state` | true if the enemy at position 1 is in overdrive, false otherwise|

Please note that the *Break* and *Overdrive* state will be updated accurately only at the last battle stage only if the parameter `ReloadPageOnLastBattle` is set to true. If at the start of the turn the enemy is not in *break state* but you happen to use a skill which triggers the *break state*, `break_state` will still be false when the condition is evaluated. Indeed, the condition is evaluated only once at the beginning of the turn.

## Enemy selection

You can select a specific enemy with the command `SelectTarget(1)`, `SelectTarget(2)` and `SelectTarget(3)`. If no target is found at the desired position, the command will be ignored.

On stages with 3 enemies, `SelectTarget(1)` will select the target at the left of the middle one, `SelectTarget(3)` will select the one in the middle and `SelectTarget(2)` will select the target at the right of the middle one.

## Potions use

You can use green potions on party members with the following syntax: `UseGreenPotionOnPartyMember(X)` where `X` is an integer number between 1 and 4 included.
![](http://game-a1.granbluefantasy.jp/assets_en/img_mid/sp/assets/item/temporary/m/1.jpg)

You can also use 1 blue potion with the following syntax: `UseBluePotion()`. Please note that this feature is only available for multiplayer raid battles and is not available for the [slave mode](https://github.com/Masuzu/ZooeyBot/wiki/Slave-mode-(slime-basting)).
![](http://game-a1.granbluefantasy.jp/assets_en/img_mid/sp/assets/item/temporary/m/2.jpg)

If no response is received after `MaxResponseTime` (when you try to use the potion on a character with full HP for instance), Zooey will automatically close the popup box which is displayed.

During Guild War events, you can also use clarity herbs on party members with the following syntax: `UseClarityHerbOnPartyMember(X)` where `X` is an integer number between 1 and 4 included.
![](http://game-a1.granbluefantasy.jp/assets_en/img_mid/sp/assets/item/event/temporary/s/2.jpg)

## Custom user variables

You can define variables for your own use whose lifetime will span the whole duration of the current battle. This means that if you define the variable `X` on the first turn of the battle, the variable `X` and any update of this variable which you would have applied in the meantime will persist during the next turns.

Some examples could be: a counter for the number of abilities used, the last turn you used a certain ability, whether you used already a summon.

There are currently 3 different types of variables which are supported:
- boolean variables (whose values can be either `true` or `false`)
- numbers
- strings (Unicode characters are also supported by these strings)

To define a boolean variable named "this_is_a_boolean_variable" whose initial value is `true`, use the following syntax: `booleans["this_is_a_boolean_variable"]=true`.

To define a "number" variable named "this_is_a_number_variable" whose initial value is `3.14`, use the following syntax: `numbers["this_is_a_number_variable"]=3.14`. You can perform common arithmetic operations on such variables (see [this link](https://www.tutorialspoint.com/lua/lua_arithmetic_operators.htm) for more details).

To define a string variable named "this_is_a_string_variable" whose initial value is `3.14`, use the following syntax: `strings["this_is_a_string_variable"]="ゾーイ"`.

To delete a variable, say the boolean variable "test" for instance, use the following syntax: `booleans["test"]=nil`

Here are some example use cases:
- Using the same script for both Assault time (AT) and non Assault time (ATなし)
https://github.com/Masuzu/ZooeyBot/issues/213
- Triggering an action only once after a condition is met
 https://github.com/Masuzu/ZooeyBot/issues/214
- Perform actions based on party member status effects
https://github.com/Masuzu/ZooeyBot/issues/220

## Support for Viramate skill and summon hotkeys

Should you use Viramate hotkeys, make sure to set the parameter `UseViramate` to true in the `ZooeyBot.ini` file.

Check that you enabled Viramate shorcuts too beforehand:
![](https://camo.githubusercontent.com/c49220b1cd031d24dc49019a4a08d7e05d6585f6/68747470733a2f2f692e696d6775722e636f6d2f4b4f74563335412e706e67)