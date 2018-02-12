## User-defined party selection

By default, Zooey will select the current party after selecting the summon to use (more on summon selection [here](https://github.com/Masuzu/ZooeyBot/wiki/Summon-selection)).

Players usually use different parties when they farm certain quests such as Dimensional Halo, using stronger parties for the nightmare mode and a party with a mystic for the Angel Halo stage in order to minimize the time spend between each raid.

It is possible to have Zooey select a different party for the nightmare mode with the parameters under the `PartySelection` section of the `ZooeyBot.ini` configuration file.

The *PartyGroup* parameters refer to the 7 party groups as seen below:
![](https://i.imgur.com/cANVmF4.png)

The *PartyDeck* parameters refer to the 6 party decks as seen below:
![](https://i.imgur.com/QxewZUp.png)

You can set these parameters to 0 to have them ignored and select the current party deck and/or party group.

## Programmatic party selection

You can also select programmatically a party based on the selected support summon. To do so, edit the Lua script referenced by the configuration parameter `PartySelectionScript` under the `PartySelection` section (by default `party_selection.lua`).
In this script, the string variable `selected_summon` (_case-sensitive_) contains the name of the selected support summon (for instance, `Kaguya`, `kaguya` - the name does not include the bless rank of the summon). The user is responsible to convert the string accordingly if the English language setting is used, due to the possible presence of a capital letter at the beginning of the summon name.

The commands `SetPreferredPartyGroup(X)` and `SetPreferredPartyDeck(Y)` will override the values defined by the parameters `PartyGroup` and `PartyDeck`, where `X` and `Y` are integer values.