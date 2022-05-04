#### General
Effective Hit Points is based on your damage reduction and health. The difference between EHP and HP is that EHP is an attemption to describe how much damage can be absorbed after all damage mitigation sources have been calculated. While this is true EHP is by its nature mainly accurate for physical damage reduction and not magical damage reduction. This is because EHP is largely affected by [damage reduction](https://github.com/Itank84/tankadin/wiki/Damage-Reduction) which in turn is largely based on armor. Since EHP most occurs as a reflection of physical effective hit points, we could call it Physical Effective Hit Points (PEHP).

The equation to calculate PEHP is:<br />
`EHP = HP / (1 - DR%)`

#### Magical Effective Hit Points (MEHP)
If there exists a physical EHP then it's safe to assume a magical EHP exists too. Royalgiraffe has done solid theorycrafting on resistance, I recommend reading his work on [EHP](https://docs.google.com/document/d/17ZJqka2Ve6GFFHR__YPQk0_5_vLhSrXUQ_Xq6K1ecxo/preview#heading=h.2nwfujlmajs) if you are interested in this matter. He has also made a [resistance calculator](https://royalgiraffe.github.io/legacy-sim/#/) that you can use. I'll use TBC data for this section.

The equation to calculate (magical) EHP is identical, but the damage reduction is magical damage reduction:<br />
`EHP = HP / (1 - DR%)`<br />

However, this is before adding in damage reducing talents. We gain 6 % from Improved Righteous Fury. Damage reducing factors are multiplicative.

This looks like `EHP = HP / (1-(DR% * DR talents))` which in TBC would be `EHP = HP / DR % * 6 %` from Improved Righteous Fury.<br />
At 20000 HP with 365 resistance you will in effect have `20000 / 1/(1-0.6875) = 64000 EHP` before damage reducing talents.<br />

Adding in 6 % to the damage reduction will look like:<br />
`20000 / 1/(1-0.6875*1.06) = 73732.72 EHP` 

#### Summary
Although MEHP will give us an indication of our expection EHP it is not as consistent as PEHP. PEHP is consistent because physical mitigation is consistent for each hit. However, MEHP isn't as reliable because magic damage is not consistent. Each magical hit _may_ deal 75% or 100% damage even if the average is much lower. Still it is an interesting concept and shouldn't be written off completely.