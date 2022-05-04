#### General
[Damage reduction](https://wowpedia.fandom.com/wiki/Damage_reduction) in its purest form is based on armor.

A simplfied damage reductionequation can be viewed as: `DR% = (Armor / (Armor + (467.5 * AttackerLevel - 22167.5))) * 100` While this can be further simplified once we know our attackers level. We know that raid bosses are 3 level higher than us, so in TBC a raid boss will be level 73 and 83 in WotLK.

Damage reduction WotLK:<br />
`DR% = (Armor / (Armor + 16635)) * 100`

Damage reduction TBC:<br />
`DR% = (Armor / (Armor + 11960)) * 100`

These equations calculates damage reduction from armor only. Damage reduction can also come from other sources like Shield Block Value, buffs, talents and self applied or external cooldowns.

#### Shield Block Value
For most bosses SBV is reliable, because you can reliably block every boss. For some bosses that dual wields it's not reliable if your [Holy Shield](https://tbc.wowhead.com/spell=27179/holy-shield) stacks get depleted faster than your Holy Shield comes off cooldown. It is not reliable for bosses which stun either.

#### Buffs
Righteous Fury reduces your damage taken by 2 % for each talent point, with 3/3 talent points it reduces all damage taken by 6 %.<br />
[Blessing of Sanctuary](https://wotlkdb.com/?spell=20911) reduces your damage taken by 3 % in WotLK.<br />
[Divine Plea](https://wotlkdb.com/?spell=54428) if specced 2/2 in [Guarded by the Light](https://wotlkdb.com/?spell=53585) and Glyphed with [Glyph of Divine Plea](https://wotlkdb.com/?item=45745).<br />

#### Talents
[Improved Righteous Fury](https://tbc.wowhead.com/spell=20470/improved-righteous-fury), see above.

[Shield of the Templar](https://wotlkdb.com/?spell=53711), added in WotLK, reduces your damage taken by 1 % for each talent point, with 3/3 talent points it reduces all damage taken by 3 %.<br />
[Guarded by the Light](https://wotlkdb.com/?spell=53585), added in WotLK, reduces your damage taken by 1 % for each talent point, with 3/3 talent points it reduces all damage taken by 3 %.

#### Cooldowns
Cooldowns such as<br />
[Divine Protection](https://wotlkdb.com/?spell=498) reduces damage taken by 50 % for 12 seconds.<br />
[Pain Suppression](https://tbc.wowhead.com/spell=33206/pain-suppression) reduces damage taken by 40 % for 8 seconds.

#### Caps
Damage reduction from armor caps out at 75%, but the additional damage reduction is added after the cap. If you cap. For simplicity sake I’ll ignore the cap in this formula and then it will look like ```DR% = (Armor / (Armor + 16635) * 100) * (1.03 * 1.03 * 1.03 * 1.06)``` which again can be simplified to ```DR% = (Armor / (Armor + 16635)) * 115.829062```

#### Spreadsheet calculators
For a thorough calculator I have made an [EHP & DR sheet](https://docs.google.com/spreadsheets/d/1w6Zlc6j4vbpgv8fldIM_47QPZk-sly2OeBVSj1Zgnhg/edit?usp=sharing) for WotLK. This sheet is adapted from JayJay's TBC [armor sheet](https://docs.google.com/spreadsheets/d/1fZDkcdOfR4o0VfZdp5wZFPaKd8DtEE-gqJKyQQUmliU/edit?usp=sharing).

