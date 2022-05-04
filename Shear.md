
[u][b]Introduction[/b][/u]
The aim of my project is to ensure that Tankadin provides accurate information based on solid theorycrafting. Since I started on this project it has come a long way. Tankadin is an ever-evolving project. The mathematical formulas in this weakaura is a reflection of the theorycrafting from the Light Club and other solid research.

[u][b]Shear.[/b][/u]
Shear cannot miss. It can be dodged, blocked or parried. Because Illidan is 3 levels higher than you, you must factor in an additional 0.6% to your dodge, parry and block.

Shear Cap:
[code]
dodge + parry + block (incl. Holy Shield) + (3*0.06) >= 101.8%.[/code]

[u][b]Crush cap[/b][/u]
Crush cap is calculated based on the following math:
[code]
miss + dodge + parry + block (incl. Holy Shield) + (4*0.06) >= 102.4%.[/code]

[u][b]Crit cap[/b][/u]
Crit cap is the state when monsters cannot land any critical blows on you, unless stated otherwise, even when you are otherwise incapacitated such as stunned/knocked down, unable to dodge/parry/block by not facing the target.

[code]5.6% for 73s
5.4% for 72s
5.2% for 71s
5% for 70s[/code]

This can be reached with either Defense, Resilience or a mix of those two. Tankadin calculates this for you and shows the result in %.

[u][b]Damage Reduction[/b][/u]
DR takes imp. Righteous Fury into account after armor cap.

[u][b]Spell hit[/b][/u]
The spell hit calculations takes Totem of Wrath, Inspiring Presence, Precision and gear into account.

[u][b]Toggle[/b][/u]
You may find a toggle for each value under the "Custom Options" tab ingame. You can also adjust the colors. 
[i]The background is scaled to fit nicely with one simulation, if you want to have all four simulations visible you need to adjust the height of the background manually.[/i]

[u][b]Simulations[/b][/u]
You can simulate your targeted avoidance with imp. Mark of the Wild, Blessing of Kings and Scroll of Agility V for both crush and Shear.

[u][b]Spell announcer[/b][/u]
Announces any resisted spell that happens for the first 10 seconds of entering combat. Always announcing Righteous Defense and Hammer of Justice resists.

[u][b]Righteous Fury[/b][/u]
When RF is inactive it will call out Righteous Fury every 10 seconds and a desaturated RF icon will flash.

RF warning will only active when you are alive, not resting, not on taxi, not mounted and not afk.

[u][b]Aura Warnings[/b][/u]

If you have Crusader Aura activated in combat while not being mounted you will see a Crusader Aura icon flashing red and you will hear “change aura” every 7th second. If you have no aura active while in combat you will hear “no aura” every 7th second.There will also be a desaturated deviation aura icon flashing. These icons share the same space as RF warning.

If you are mounted but don't have Crusader Aura activated a desaturated Crusader Aura icon will appear. However, there is no additional text or sound warning.

[u][b]Author[/b][/u]
Made by Itank on Firemaw EU. You may find me on Light Club discord, where the latest and hottest theorycrafting and discussion of TBC paladins takes place. Visit us at https://discord.gg/lightclubtbc

[u][b]Credits[/b][/u]
[list][li]The EHP and DR equation is inspired by [url=https://docs.google.com/spreadsheets/d/1fZDkcdOfR4o0VfZdp5wZFPaKd8DtEE-gqJKyQQUmliU/edit#gid=0]Jayjay's Armor Sheet[/url].[/li][li]Tankadin is inspired by [url=https://wago.io/LxgxT9RDn]Tankadin WA[/url] and [url=https://wago.io/dlM3-FUJ-]Tankadin II[/url].[/li][/list]