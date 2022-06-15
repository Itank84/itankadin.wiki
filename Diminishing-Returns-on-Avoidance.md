# Diminishing Returns on Avoidance

With Wrath of the Lich King diminishing returns was introduced on avoidance, therefore I've been going through old research and the following post is a summary of said research. All sources are cited at the bottom. 

Dodge, parry, and miss are subject to diminishing returns. Block is not. When you determine how much dodge/parry/miss you gain from rating or defense, it must be converted into the diminished amount. The diminished amount is what is added to your dodge/parry/miss chance.

Another important note: Only mobs four (4) levels higher than you can deal crushing blows therefore rending crushing blows in a raid environment a thing of the past. In TBC when crushing blows were a thing you could combine dodge, parry, block and miss of 102.4 % and be immune to crushing blows, in that sense block could be observed as both avoidance and mitigation at the same time. However, with this change to crushing blow there aren't any crush cap anymore and block will only work as mitigation, therefore when we are now talking about avoidance we only talk about the real avoidance, sometimes called hard avoidance, namely dodge, parry and miss that results in you avoiding the attack completely.

Diminishing returns is the principle that further inputs into a system produce ever lower increases in outputs. Basically, you get less avoidance for every point of rating than you got for the last one.

#### Some things worth noting:
* The diminishing returns on dodge, parry, and chance to be missed are independent of each other. Each has its own cap and formula.
* Avoidance contributed by defense is subject to diminishing returns, as will be shown below.
* Your base avoidance and avoidance given by talents and racials is NOT subject to diminishing returns, and are not included in the formulas. Just add them on at the end.
* The dodge and parry numbers shown on your character sheet do have diminishing returns taken into account.
* The miss chance on the defense tooltip does not have diminishing returns taken into account (see below for how to calculate miss chance).

The total change in an avoidance type (i.e. dodge, parry, or miss) from all sources (rating, defense, agility, etc.) must be calculated together so that the result correctly takes the diminishing returns into account. When considering an item and whether it is an upgrade or not, a total recalculation of each avoidance type using the new item's stats and all stats from other items, buffs, etc. must be performed.

#### Numbers
* 45.25 Dodge Rating = 1 % dodge (pre-3.2.0: 39.348 Dodge Rating = 1 % dodge)
* 45.25 Parry Rating = 1 % parry (pre-3.2.0: 49.18 Parry Rating = 1 % parry)
* Base stats: 3.2685 % dodge, 5 % parry, 5 % block and 5 % miss.
* Miss chance is not shown on the character sheet, but it is established 5 %.

#### Defense
If your character is level 80 and 400/400 defense skill, your avoidance is not modified. However, if your defense skill is not maxed yet, your Ab calculation actually needs to take this into account.
You can find the equation on wowwiki. For simplicity sake and raiding purposes I will assume 400/400 defense skill in the calculator I have created. 

#### Dodge
Suppose a Paladin has 5.0349 % (3.2685 % + 1.7664 %) dodge when naked, with +22 agility from gear, +255 defense on gear, and +218 dodge rating on gear:

First, calculate the base dodge chance from gear:
1. Convert defense rating to defense skill: `255 / 4.9185 = 51.84` defense skill
1. Floor the defense skill before converting to dodge chance
1. Convert defense skill to base dodge chance: `51 * 0.04 = 2.04 %`
1. Convert dodge rating to base dodge chance: `218 / 45.25 = 4.81767955801 %`
1. Convert agility to base dodge chance: `22 * 0.019200 = 0.4224 %`
1. Calculate A as the sum of dodge from step 3, 4, and 5: A = `2.04 + 4.81767955801 + 0.4224`
1. Calculate k/A: `0.956/(2.04 + 4.817679558 + 0.4224) = 0.13132`
1. Calculate 1/c + k/A: `0.01135 + 0.13132 = 0.14267`
1. The result from step 8 is 1/Ad, so now invert it: `1/0.14267 = 7.00918 %`. This is Ad, the diminished amount of dodge actually gained

Now add the diminished dodge from gear to the dodge when naked and dodge from talents and the Paladin will end up with `5.03 % + 7.01 % + 5 % = 17.04 %` dodge

#### Parry
Suppose the same Paladin has 5% parry when naked, with +255 defense rating on gear, and +375 parry rating on gear:

First, calculate the base parry chance from gear:
1. Convert defense rating to defense skill: `255/4.9185 = 51.84507` defense skill
1. Floor the defense skill before converting to parry chance
1. Convert defense skill to base parry chance: `51 * 0.04 = 2.04 %`
1. Convert parry rating to base parry chance: `375/45.25 = 8.28729 %`
1. Calculate A as the sum of parry from step 3 and 4: A = `2.04 + 8.28729`
1. Calculate k/A: `0.956/(2.04 + 8.28729) = 0.09257`
1. Calculate 1/c + k/A: `0.02128 +  0.09257 = 0.11385`
1. The result from step 7 is 1/Ad, so now invert it: `1/ 0.11385 = 8.78349 %`. This is Ad, the diminished amount of parry actually gained

Now add the diminished parry from gear to the parry when naked and parry from talents and the Paladin will end up with `5 % + 8.78 % + 5 % = 18.78 %` parry

#### Miss
We know that each point of defense skill increases your chance to be missed by 0.04%, and that defense is currently the only way to increase your chance to be missed. Suppose the same Paladin has +255 defense rating on gear:

First, calculate the base miss chance from gear:
1. Convert defense rating to defense skill: `255/4.9185 = 51.84` defense skill
1. Floor the defense skill before converting to miss chance
1. Convert defense skill to base moss chance: `51 * 0.04 = 2.04 %`
1. Calculate A as the value from step 3: A = 2.04 %
1. Calculate k/A: `0.956/2.04 = 0.46863`
1. Calculate 1/c + k/A: `0.06250 + 0.46863 = 0.53113`
1. The result from step 6 is 1/Ad, so now invert it: `1/0.53113 = 1.88278 %`. This is Ad, the diminished amount of miss actually gained

Now add the diminished miss from gear to the base chance to be missed and the warrior will end up with `5 % + 1.88 % = 6.88 %` chance to be missed. 

#### How does DR on Avoidance matter for you?
* The most important thing to consider is when looking at an item is that it's value will change once you apply to your gear set and calculate your total avoidance due to DR. 
* This will most often only be relevant when comparing minute details of items of equal level. 
* Due to DR you can forget about becoming untouchable in a 100% avoidance set.

#### Diminishing Returns Calculator
https://docs.google.com/spreadsheets/d/1N47_f18sveZe8NOY4_HlHvIGBEW2zYx9k7Wp-Nk_pzo/edit?usp=sharing

#### Summary
* Optimal ratio of defense to dodge is somewhere between 3:2 and 2:1, while staying above crit cap at 5.6 %.
* Don't bother with parry rating (unless the item itself is better than what you have already).
* Do not gem for parry, ever.

#### Dodge Graph
A graphical representation of how dodge diminishes 

![](https://i.gyazo.com/7f5fd217a6ce42fe19420b6234038e06.png)¨

Undiminished dodge or raw dodge is the dodge observed in step 6.

#### Parry Graph
A graphical representation of how parry diminishes 

![](https://i.gyazo.com/7919d2e1dd7660f8339deb8cac50f612.png)

Undiminished parry or raw parry is the parry observed in step 5.

#### Sources:
[EJ - The Protection Paladin Field Manual (WoW-3.0/WotLK)](https://web.archive.org/web/20090507212337/http://elitistjerks.com/f76/t37172-protection_paladin_field_manual_wow_3_0_wotlk/)<br />
[Tankspot - Diminishing Returns Avoidance](https://web.archive.org/web/20090416205150/http://www.tankspot.com/forums/f63/40003-diminishing-returns-avoidance.html)<br />
[Wowwiki - Melee Diminishing Returns](https://wowwiki-archive.fandom.com/wiki/Melee_diminishing_returns)<br />
[Wowwiki - Dodge](https://wowwiki-archive.fandom.com/wiki/Dodge?oldid=2334871)<br />
[Wowwiki - Parry](https://wowwiki-archive.fandom.com/wiki/Parry?oldid=2335125)<br />
[Wowwiki - Combat Rating System](https://wowwiki-archive.fandom.com/wiki/Combat_rating_system?oldid=2312524)<br />