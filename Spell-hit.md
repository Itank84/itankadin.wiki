#### General
While the Paperdoll frame only accounts for Spell Hit Rating from gear, Tankadin calculates Spell Hit from all sources. This includes buffs like [Totem of Wrath](https://tbc.wowhead.com/spell=30706/totem-of-wrath) and [Inspiring Presence](https://tbc.wowhead.com/spell=28878/inspiring-presence), talents like [Precision](https://tbc.wowhead.com/spell=20193/precision) and Spell Hit Rating from gear. We are heavily impacted by hit, but in particular spell hit. Almost every action we take can miss, including Consecration. Only the first tick of Consecration will show up as resisted in the logs, if any of the remaining ticks are resisted the tick is just removed from the log.

#### Abilites
Abilites that is affected by Spell hit in TBC:
* Righteous Defense
* Judgement
* Consecration
* SoV application
* Holy Shield hits
* Ret aura
* Thorns buff

#### Spell Hit Table
Spell Hit required for levels:
|lvl|Spell Hit %|Spell Hit Rating
|-----------|-----------|-----------|
|73|16 %|202|
|72|5 %|63|
|71|4 %|50.5|
|70|3 %|37.9|

In TBC you will always have 1 % chance to miss, this is removed in WotLK.