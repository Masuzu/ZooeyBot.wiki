# List of buff IDs and other goodies

You will find here a list of common effect IDs to help you use [active status effects](https://github.com/Masuzu/ZooeyBot/wiki/Lua-scripts#active-status-effects) in your Lua scripts.
Effects are ordered by ID.

**[Common buffs](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)#common-buffs)**

**[Common Ailments](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)#common-ailments)**

**[Summon and stage-specific effects](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)#summon-and-stage-specific-effects)**

**[Character specific](https://github.com/Masuzu/ZooeyBot/wiki/Lua-Scripts-(character-specific)#character-specific)**

## Common buffs

1001 **ATK Boosted**

1003 **Veil**
*Negates the next debuff effect*

1004 **Double Attack Rate Boosted**

1019 **DEF Boosted**

1019_0_X **X% damage cut**
*For instance, 1019_0_100 is the ID of the buff effect 100% DMG Cut*.

1019_1_X **X% cut to fire DMG**
*For instance, 1019_1_60 is the ID of the buff effect 60% cut to fire DMG*.

1019_2_X **X% cut to water DMG**
*For instance, 1019_2_60 is the ID of the buff effect 60% cut to water DMG*.

1019_3_X **X% cut to earth DMG**
*For instance, 1019_3_60 is the ID of the buff effect 60% cut to earth DMG*.

1019_4_X **X% cut to wind DMG**
*For instance, 1019_4_60 is the ID of the buff effect 60% cut to wind DMG*.

1027 **Gravity**
*Special attack max charge turn is extended*

1028 **Unchallenged**
*Next damage received will be ineffective*

1044 **Triple Attack Rate Boosted**

1067 **Fire ATK Boosted**

1068 **Water ATK Boosted**

1069 **Earth ATK Boosted**

1070 **Wind ATK Boosted**

1073 **Lethal Attack Dodged**
*Can withstand lethal DMG (Leaves 1 HP)*

1075 **Substituted**

1104 **ATK Boosted (Stackable)**
*Receives foe attack in place of an ally (Excludes all-foe all-ally attacks)*

1158 **Healing Boosted**
*Heal skill's healing amount is boosted (Stackable)*

1160 **Healing Cap Boosted**
*Heal skill's healing cap is boosted (Stackable)*

1279 **Critical Hit Rate Boosted**
*DMG is slightly boosted for critical hits*

1313 **Mirror Imaged**
*Next one-to-one attack received will be ineffective (Effect removed on next all-foe all-ally attack)*

1541 **Counters on Dodge**
*Dodge and counter one-ally attacks*

1469 **DMG Cap Boosted**

## Common ailments

1008 **Poisoned**
*HP is lowered on every turn*

1010 **ATK Lowered**

1020 **DEF Lowered**

1022 **Water DEF Lowered**

1023 **Earth DEF Lowered**

1024 **Wind DEF Lowered**

1032 **Blinded**
*Attacks have a slight chance to miss*

1083 **Burned**
*HP is lowered on every turn*

1101 **Charmed**
*Attacks are slightly limited*

1102 **Paralyzed**
*Can't attack*

1103 **Putrefied**
*HP is lowered on every tur*

1106 **Double Attack Rate Lowered**

1107 **Triple Attack Rate Lowered**

1111 **Skill Sealed**
*Can't use skills*
Note: character/enemy specific ID? To be confirmed

1122 **Fire ATK Lowered**

1263 **Asleep**
*Can't attack and takes big DMG (Ends upon taking DMG)*

1272 **Collapsed**
*Charge bar is lowered on every turn*

1406 **Charge Bar Slowed**
*Charge bar speed is lowered*

1492 **Hostility Lowered**
*Less likely to be attacked*

1524 **Debuff Resistance Lowered (Stackable)**

## Summon and stage-specific effects

1273 **Autorevived**
*Kaguya's aura*

6064 **C.A. DMG Boosted (1 time)**
*FLB Bahamut active effect*


## Character specific

Characters are in alphabetical order.

###  [Korwa](https://gbf.wiki/Korwa)

You can access the number of Korwa's fils in your Lua scripts through the integer variable `num_korwa_fils`. It will be a number between 0 and 10 included. If Korwa is dead, then `num_korwa_fils` will be 0.

![](https://gbf.wiki/images/thumb/c/c4/Korwa_B.png/480px-Korwa_B.png)

**Fil**
*Magically infused thread. It is used up by Korwa's charge attack.*
```
15331 (1)
15332 (2)
15333 (3)
15334 (4)
15335 (5)
15336 (6)
15337 (7)
15338 (8)
15339 (9)
153310 (10)
```

1534 **Astute**
*Triple attack rate is boosted
Double attack rate is boosted*

1535 **Esprit**
*Debuff effect success rate is boosted
ATK is boosted*

1536 **Col**
*HP is restored on every turn
DEF is boosted*

###  [Korwa (Summer)](https://gbf.wiki/Korwa_(Summer))

![](https://gbf.wiki/images/thumb/9/95/Korwa_%28Summer%29_A.png/480px-Korwa_%28Summer%29_A.png)

**Fil**
*Magically infused thread. It is used up by Korwa's charge attack.*
```
15331 (1)
15332 (2)
15333 (3)
15334 (4)
15335 (5)
15336 (6)
15337 (7)
15338 (8)
15339 (9)
153310 (10)
```

1534_4
**Coquetterie**
*Double attack rate is boosted
ATK is boosted*

1536_2
**Magnifique**
*Chance to lessen DMG taken
DEF is boosted*

6091
**Coudres**
*Can't do one-foe attacks*

### [Lecia](https://gbf.wiki/Lecia_(Grand))

![](https://gbf.wiki/images/thumb/7/7f/Lecia_%28Grand%29_B.png/480px-Lecia_%28Grand%29_B.png)

1181 **Jammed**
*ATK is greatly boosted as HP is lowered*

1383 **Bonus Wind DMG**
*Deals bonus wind DMG for one-foe one-ally attacks*

133201 **Issue Orders**
*Issuing orders (Order type is determined by the first ally skill used)*

**ATK Orders**
*Issuing orders (Boost increases with each ally DMG skill used)*
```
133211(1)
133212(2)
133213(3)
133214(4)
133215(5)
```

**Buff Orders**
*Issuing orders (Boost increases with each ally buff skill used)*
```
133221(1)
133222(2)
133223(3)
133224(4)
133225(5)
```

**Debuff Orders**
*Issuing orders (Boost increases with each ally debuff skill used)*
```
133231(1)
133232(2)
133233(3)
133234(4)
133235(5)
```

**Healing Orders**
*Issuing orders (Boost increases with each ally healing skill used)*
```
133241(1)
133242(2)
133243(3)
133244(4)
133245(5)
```

### [Mahira](https://gbf.wiki/Mahira)

![](https://gbf.wiki/images/thumb/5/59/Mahira_A.png/480px-Mahira_A.png)

6019 **Zeal of the Feather**
*ATK is boosted, DEF is boosted, C.A. DMG Cap Boosted, Duble attack rate is boosted, Triple attack rate is boosted*

**Drum Beat**
*Gain stars by attacking foes (Boost to Spirit Drums based on the number of stars)*
```
60151(1)
60152(1)
60153(1)
60154(2)
60155(2)
60156(2)
60157(3)
60158(3)
60159(3)
60150(4)
```

### [Seox](https://gbf.wiki/Seox)

![](https://gbf.wiki/images/thumb/4/47/Seox_C.png/480px-Seox_C.png)

1028 **Unchallenged**
*Next damage received will be ineffective*

1044 **Triple Attack Rate Boosted**

1104 **ATK Boosted (Stackable)**

1313 **Mirror Imaged**
*Next one-to-one attack received will be ineffective (Effect removed on next all-foe all-ally attack)*

1445 **Damage Cap Boosted (Stackable)**

1492 **Hostility Lowered**
*Less likely to be attacked*

1511_29 **Gate of Demons**
*ATK is boosted on every turn \/ When HP is lowered, triple attack rate is boosted and gains drain*

1541 **Counters on Dodge**
*Overrides one-foe one-ally attack and strikes foe*

1566 **Dodge Rate Boosted**
*Immune to DMG and debuffs for a fixed amount while in effect*

### [Zooey](https://gbf.wiki/Zooey_(Summer))

![](https://gbf.wiki/images/thumb/a/a6/Zooey_%28Summer%29_A.png/480px-Zooey_%28Summer%29_A.png)

1028 **Unchallenged**
*Next damage received will be ineffective*

1180 **Drain**
*Damage dealt is partially absorbed to HP　(Can't be removed)*

1181 **Jammed**
*ATK is greatly boosted as HP is lowered*