## Aura filters in retail

All the below mentioned "filter lists" are official Blizzard APIs.  
Filtering in retail is very basic starting in patch 12.0 and going forward.  
It is no longer possible to implement custom "Whitelists" and "Blacklists" based on names or IDs.  
For the technical side of this updated aura filtering process please refer to the [Warcraft Wiki Page](https://warcraft.wiki.gg/wiki/API_C_TooltipInfo.GetUnitAura).

## Where to add or remove filters in ElvUI

Go into the options tab for whatever Unitframe or Nameplate you want to edit.  
Click on Auras and then select either Buffs or Debuffs.  
In each tab you'll find "Filters" in which you can select from the below mentioned.  

## Main checkboxes

`Player:`
- Displays all auras cast by yourself.
- Checking this overrides all choices made inside the "Player" group.  

`Player Dispellable:`
- Displays all auras your current specialization and talent setup can dispell.
- Only works for highlighting/glow and only shows icons if the aura is not flagged "Private".  

## Player & Others Checkboxes

`Important:` Displays "Important" auras. There is no documentation or info whether an aura is important or not.  

`Raid:` Displays "Raid" auras. This is usually everything you apply except mounts, tabards and other permanent auras.  
`Raid Frames:` Displays Blizzards "Hots and Shields"-Whitelist (List of spells posted below).  

`Is Cancelable:` Displays buffs which you are able to cancel using right-click or /cancelaura name.  
`Not Cancelable:` Displays buffs which you can not cancel using right-click or /cancelaura name.  

`Crowd Control:` Displays "CC" debuffs. There is no documentation or info whether a debuff is considered CC or not.  

`Big Defensive:` Displays "Big Defensive" buffs. There is no documentation whether a buff is considered a Big Defensive or not.  
`External Defensive:` Displays buffs like Pain Suppression and Life Cocoon. There is no list of included auras in this filter.  

## Spells whitelisted in the "Raid Frames" filter

**Addons can not modify these lists - no adding or removing spells**  

`Preservation Evoker:`
- Echo (364343)
- Reversion (366155) + (367364)
- Dream Breath (355941) + (376788)
- Time Dilation (357170)

`Augmentation Evoker:`
- Ebon Might (395152)
- Prescience (410089)
- Shifting Sands (413984)
- Inferno's Blessing (410263)
- Sense Power (361022)

`Restoration Shaman:`
- Riptide (61295)
- Earth Shield (974)

`Discipline Priest:`
- Atonement (194384)
- Pain Suppression (33206)
- Power Word: Shield (17)
- Void Shield (1253593)

`Mistweaver Monk:`
- Renewing Mist (119611)
- Enveloping Mist (124682)
- Soothing Mist (115175)
- Life Cocoon (116849)

`Restoration Druid:`
- Rejuvenation (774)
- Germination (155777)
- Lifebloom (33763)
- Regrowth (8936)
- Wild Growth (48438)
- Ironbark (102342)

`Holy Paladin:`
- Beacon of Light (53563)
- Beacon of Faith (156910)
- Glimmer of Light (287280)
- Blessing of Sacrifice (6940)
- Blessing of Protection (1022)
- Sacred Shield (20925)
- Eternal Flame (156322)

`Holy Priest:`
- Renew (139)
- Prayer of Mending (41635)
- Echo of Light (77489)
- Guardian Spirit (47788)