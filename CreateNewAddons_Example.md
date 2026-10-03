<!-- author: TRNEEDANAME -->

# How to create an addon

## Steam Page

Every addon for Militia Gear, Militia Overhaul and other related mods will be structured the same way (at least, the one I make) for ease of use.

```bbcode
[h1] Militia {Gear} {Overhaul} : MOD NAME addon [/h1]

short description (~2 lines)

[h2] {Major} {Minor} mod Tags : TAG_1 - TAG_2 - TAG_N [/h2]
[url=https://steamcommunity.com/app/268500/workshop/] Link for the mod which the addon is derived from[/url]

Long description

[h3] Authors / Credits [/h3]
```

## Example for A Better Barracks : TLE

```bbcode
[h1] Militia Gear : A Better Barracks : TLE addon [/h1]

Add support for A Better Barracks to Militia Gear (items and stats), this also includes the abilities added to the weapons.

[h2] Major mod : [b]TIER - ABILITIES - WEAPONS[/b] [/h2]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=1537675645] A Better Barracks: TLE [/url]

This addons change the Militia's weaponry to match DerBK's A Better Barracks mod, this includes :
[list]
[*] Stats
[*] Grenades and other items
[*] Weapons's Abilities
[/list]

[h3] Weapons changes [/h3]

[list]
[h4] Shotgun [/h4]
[*] + provides Deep Cover
[*] + damage is the highest of all primaries
[*] - Single Reload, every reload action only reloads a single shot
[*] - Aim/Range table has been modified, the shotgun is now less accurate at medium to long range

[h4] Cannon [/h4]
[*] + high environmental damage
[*] + lots of ammo
[*] + has "Spray" ability which doesn't end the turn but carries an aim penalty
[*] - heavy weapon: 2 actions per shot
[*] - requires 2 actions to reload

[/h4] Sniper Rifle [/h4]
[*] + provides Squad Sight
[*] + armor pierce
[*] - heavy weapon: 2 actions per shot
[/list]

You see that the addon include every weapon change, except the mod slot changes, as the Militia's weapons do not have them by default (except the Hero and unique weapons)
The attachemnts used by such weapons are the base game ones, therefore, they will be changed (the stock changes will have AI to support it)

[h3] Items / Grenades changes [/h3]
[list]
[*] The [b]HE grenade[/b] does only little damage (1-3), but shreds two points of armor and deals excellent damage to cover and other environmental objects.
[*] The [b]Flechette[/b] grenade deals very good damage (3-5) and pierces 1 point of armor, but doesn't shred and deals next to no damage to surroundings 
[/list]

[h3] Not included [/h3]

This addon does not include AI changes nor abilities, for that, please refer to [url=ToAdd] Militia Overhaul : A Better Barracks addon[/url]

[h3] Authors and credits [/h3]
[list]
[*] [url=https://steamcommunity.com/profiles/76561197986016566/myworkshopfiles/?appid=268500] DerBK[/url] : for making A Better Barracks.
[/list]
```

**If you are a mod maker and plan to make your own addons, please try to refer to the template above for ease of use and simplicity.**
