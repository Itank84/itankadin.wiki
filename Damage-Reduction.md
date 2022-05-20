#### General
[Damage reduction](https://wowpedia.fandom.com/wiki/Damage_reduction) in its purest form is based on armor.

A simplfied damage reductionequation can be viewed as: `DR% = (Armor / (Armor + (467.5 * AttackerLevel - 22167.5))) * 100` While this can be further simplified once we know our attackers level. We know that raid bosses are 3 level higher than us, so in TBC a raid boss will be level 73 and 83 in WotLK.

Damage reduction WotLK:<br />
`DR% = (Armor / (Armor + 16635)) * 100`

Damage reduction TBC:<br />
`DR% = (Armor / (Armor + 11960)) * 100`

These equations calculates damage reduction from armor only. Damage reduction can also come from other sources like Shield Block Value, buffs, talents and self applied or external cooldowns.

Tankadin shows you your total armor. If you want to calculate it manually or want to know how armor is being calculated by the game, Emrus has written this armor calculator:<br />
`total armor = (gear_armor * ( 1+ toughness) * (1 + imp_loh) + agi * 2) * (1 + inspiration) + enchants + potions`

#### Shield Block Value
For most bosses SBV is reliable, because you can reliably block every boss. For some bosses that dual wields it's not reliable if your [Holy Shield](https://tbc.wowhead.com/spell=27179/holy-shield) stacks get depleted faster than your Holy Shield comes off cooldown. It is not reliable for bosses which stun either.

#### Buffs
Righteous Fury reduces your damage taken by 2 % for each talent point, with 3/3 talent points it reduces all damage taken by 6 %.<br />
[Blessing of Sanctuary](https://wotlkdb.com/?spell=20911) reduces your damage taken by 3 % in WotLK.<br />
[Divine Plea](https://wotlkdb.com/?spell=54428) if specced [Guarded by the Light](https://wotlkdb.com/?spell=53585) for 100% uptime and Glyphed with [Glyph of Divine Plea](https://wotlkdb.com/?item=45745) which reduces all damage taken by 3 % while Divine Plea is active.<br />

#### Talents
[Improved Righteous Fury](https://tbc.wowhead.com/spell=20470/improved-righteous-fury), see above.

[Shield of the Templar](https://wotlkdb.com/?spell=53711), added in WotLK, reduces your damage taken by 1 % for each talent point, with 3/3 talent points it reduces all damage taken by 3 %.<br />
[Guarded by the Light](https://wotlkdb.com/?spell=53585), added in WotLK, reduces your spell damage taken by 3 % for each talent point, with 2/2 talent points it reduces spell damage taken by 6 %.

#### Cooldowns
Cooldowns such as<br />
[Divine Protection](https://wotlkdb.com/?spell=498) reduces damage taken by 50 % for 12 seconds.<br />
[Pain Suppression](https://tbc.wowhead.com/spell=33206/pain-suppression) reduces damage taken by 40 % for 8 seconds.

#### Caps
Damage reduction from armor caps out at 75%, but the additional damage reduction is added after the cap. If you cap. For simplicity sake I’ll ignore the cap in this formula and then it will look like ```1 - (1 - DR %) * (1 - 0.03) * (1 - 0.03) * (1 - 0.03) * (1 - 0.06)``` which again can be simplified to ```1 - (1 - DR %) * 0.85791262```

#### EHP and DR Calculators
You can calculate your TBC and WotLK [EHP and damage reduction](https://docs.google.com/spreadsheets/d/1w6Zlc6j4vbpgv8fldIM_47QPZk-sly2OeBVSj1Zgnhg/edit?usp=sharing) here.
