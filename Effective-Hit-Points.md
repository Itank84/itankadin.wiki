#### General
Effective Hit Points is based on your damage reduction and health. The difference between EHP and HP is that EHP is an attemption to describe how much damage can be absorbed after all damage mitigating sources have been calculated. 

#### Physical Effective Hit Points (PEHP)
EHP is by its nature mainly accurate for physical damage reduction because physical mitigation consistently mitigates damage from each hit. EHP is affected by [damage reduction](https://github.com/Itank84/tankadin/wiki/Damage-Reduction) which is based on armor. Since EHP most occurs as a reflection of physical effective hit points we could call it Physical Effective Hit Points (PEHP), but we mostly just call it EHP.


The equation to calculate PEHP is:<br />
`EHP = HP / (1 - DR%)`

#### Magical Effective Hit Points (MEHP)
If you wish to know how Resistance works you can visit [Royalgiraffe's GitHub](https://royalgiraffe.github.io/).

The equation to calculate (magical) EHP is identical, but the damage reduction is magical damage reduction:<br />
`EHP = HP / (1 - DR%)`

We can also take damage reducing talents into the equation `EHP = HP / (1-(DR %) * (1 - DR % from talents)`.<br />
Damage reducing talents in TBC is Improved Righteous Fury with 6 %.<br />

I use Royalgiraffe's [Resistance Calculator](https://royalgiraffe.github.io/legacy-sim/#/) to see the damage reduction for magical hits. With 365 resistance you will have 68.75% damage reduction on average. With 16000 HP you are looking at `16000 / (1-0.6875) = 51200 EHP` before damage reducing talents and `16000 / ((1-0.6875)*(1 - 0.06)) = 54468 EHP` with damage reducing talents.

However, MEHP is not consistent because magical hits are not. Each magical hit _may_ deal 75% or 100% damage even if the average is much lower.