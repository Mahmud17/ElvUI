## Aura filters in retail

All the below mentioned "filter lists" are official Blizzard APIs.  
Filtering in retail is very basic starting in patch 12.0 and going forward.  
It is no longer possible to implement custom "Whitelists" and "Blacklists" based on names or IDs.  
For the technical side of this updated aura filtering process please refer to the [Warcraft Wiki Page](https://warcraft.wiki.gg/wiki/API_C_TooltipInfo.GetUnitAura).  

## TL:DR + Q&A

`Can I reposition spell x or y ?`  
- Only if its part of the "Aura Indicator(Class)" Dropdown in the "Filters" tab of the ElvUI options.  
- You can not add more spells to this Blizzard pre-defined list.  

`Can I blacklist/whitelist spell x or y ?`  
- Addons don't get access to aura data such as name or ID.  
- The above is impossible unless the ID is part of the list further down this page.  

`Why is there no highlight for dispellable debuff xyz ?`
- If the usual frame coloring highlight does not work for a very specific mechanic/debuff,  
that means Blizzard flagged it as a "Private Aura" and there is nothing you can do about it  
other than displaying the Private Aura container on the frame.

`How can I hide aura x or y from my frames ?`
- Not possible unless the id is part of the spells listed further down this page.

`How can I show aura x or y on my frames ?`
- Not possible unless the id is part of the spells listed further down this page,  
in which case you can go in Filters > Aura Indicator(Class) and configure them  
from the Dropdown called "Select Spell".

## How to add or remove filters in ElvUI

Go into the options tab for whatever Unitframe or Nameplate you want to edit.  
Click on Auras and then select either Buffs, Debuffs or Custom.  
In each tab you'll find "Filters" in which you can select from the below mentioned.  

To give one very basic example: If you want to work on your party frames you should go into  
UnitFrames > Group Units > Party > Auras > Then choose Buffs or Debuffs > Then click Filters  

## Main checkboxes

`Player:`
- Displays all auras cast by yourself.
- Checking this overrides all choices made inside the "Player" group.  

`Player Dispellable:`
- Displays all auras your current specialization and talent setup can dispell.
- Only works for highlighting/glow and only shows icons if the aura is not flagged "Private".  

`Blocklist:`
- Blocks all listed ids from showing up on the frame.  
- Full list of ids/spells is listed further down this page under "More whitelisted IDs".  
- You can **not** add more ids to this list. Blizzard pre-defined this list.  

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
- 355941 - Dream Breath
- 363502 - Dream Flight
- 364343 - Echo
- 366155 - Reversion
- 367364 - Echo Reversion
- 373267 - Lifebind
- 376788 - Echo Dream Breath

`Augmentation Evoker:`
- 360827 - Blistering Scales
- 395152 - Ebon Might
- 410089 - Prescience
- 410263 - Inferno's Blessing
- 410686 - Symbiotic Bloom
- 413984 - Shifting Sands

`Resto Druid:`
- 774 - Rejuv
- 8936 - Regrowth
- 33763 - Lifebloom
- 48438 - Wild Growth
- 155777 - Germination

`Disc Priest:`
- 17 - Power Word: Shield
- 194384 - Atonement
- 1253593 - Void Shield

`Holy Priest:`
- 139 - Renew
- 41635 - Prayer of Mending
- 77489 - Echo of Light

`Mistweaver Monk:`
- 115175 - Soothing Mist
- 119611 - Renewing Mist
- 124682 - Enveloping Mist
- 450769 - Aspect of Harmony

`Restoration Shaman:`
- 974, 383648 - Earth Shield
- 61295 - Riptide
- 207400 - Ancestral Vigor
- 382024 - Earthliving Weapon
- 444490 - Hydrobubble

`Holy Paladin:`
- 53563 - Beacon of Light
- 156322 - Eternal Flame
- 156910 - Beacon of Faith
- 1244893 - Beacon of the Savior

## More whitelisted IDs (usually used in Aura Highlight and/or Blocklist)

**Addons can not modify these lists - no adding or removing spells**  

`Long-term Raid Buffs:`
- 1126 - Mark of the Wild
- 1459 - Arcane Intellect
- 6673 - Battle Shout
- 21562 - Power Word: Fortitude
- 369459 - Source of Magic
- 462854 - Skyfury
- 474754 – Symbiotic Relationship

`Blessing of the Bronze Auras:`
- 381732 - Death Knight
- 381741 - Demon Hunter
- 381746 – Druid
- 381748 – Evoker
- 381749 – Hunter
- 381750 – Mage
- 381751 – Monk
- 381752 – Paladin
- 381753 – Priest
- 381754 – Rogue
- 381756 – Shaman
- 381757 – Warlock
- 381758 - Warrior

`Long-term Self Buffs:`
- 433568 - Rite of Sanctification
- 433583 - Rite of Adjuration

`Rogue Poisons:`
- 2823 - Deadly Poison
- 8679 - Wound Poison
- 3408 - Crippling Poison
- 5761 - Numbing Poison
- 315584 - Instant Poison
- 381637 - Atrophic Poison
- 381664 - Amplifying Poison

`Shaman Imbuements:`
- 319773 – Windfury Weapon
- 319778 – Flametongue Weapon
- 382021, 382022 – Earthliving Weapon
- 457496, 457481 – Tidecaller's Guard
- 462757, 462742 – Thunderstrike Ward
