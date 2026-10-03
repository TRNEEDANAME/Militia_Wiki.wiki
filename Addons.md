<!-- author: TRNEEDANAME -->
<!-- link: [Militia Gear](Militia-Gear.md) -->

# Addons

**This file will explain any and all addons made for this mod**

## To clarify
There are two types of addons

- Major
- Minor

### Major addons

There can only be one major addon active at a time (unless you want to maintain a custom mod).

These change the mod's logic (eg. tiers addons).
There are different type of Major, they will be typed like such `*Major* : TAG_1 - TAG_2`
Such tags includes : `TIER`, `ABILITIES`, this list is non-exhaustive and can change at any time.

### Minor addons

There can be multiples of them active at a time, these do not interfere with each other.
These add new weapon type, unit, behaviour and such.

## 5 tier weapons : Major -- TIER

### Mods needed

- [Long War of the Chosen](https://steamcommunity.com/sharedfiles/filedetails/?id=2683996590) or [Iridar's Five Tier Weapon Overhaul - Vanilla Balance](https://steamcommunity.com/sharedfiles/filedetails/?id=2406120902)

this addon will add a 5 tier setup, using laser and coil tech.
This addon can be used with either LWOTC or 5TWO by Iridar (more information in the config files)

Specific files

```ini
XComMilitiaGearLaserCoilWeapons.ini
XcomMilitiaGearLaserCoilGlobal.ini
```

The first file `XComMilitiaGearLaserCoilWeapons.ini`, set up the statistics used by the weapons, such as aim, abilities, damage...

The second file `XcomMilitiaGearLaserCoilGlobal.ini`, allow for the customisation of the addon's behaviour, such as which mod's should be loaded (see below for more information), and other global toggles.

## Stukov's weapon tier overhaul : Major -- TIER

The first file `XComMilitiaGearStukovTierWeapons.ini`, set up the statistics used by the weapons, such as aim, abilities, damage...

<!-- TODO
Check Stukov's mod to see if this file is needed.

The second file `XcomMilitiaGearStukovTierGlobal.ini`, allow for the customisation of the addon's behaviour.
-->

## A Better Barracks : Major -- ABILITIES - WEAPONS
[A Better Barracks: TLE](https://steamcommunity.com/sharedfiles/filedetails/?id=1537675645)

The first file `XComMilitiaGearABBWeapons.ini`, set up the statistics used by the weapons, such as aim, abilities, damage...

<!-- TODO
Check ABA if this file is needed
The second file `XcomMilitiaGearABAGlobal.ini`, allow for the customisation of the addon's behaviour.
-->

## Weapon And Item Overhaul : Major -- WEAPONS
[Weapon and Item Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=2091410349)

The first file `XComMilitiaGearWIOWeapons.ini`, set up the statistics used by the weapons, such as aim, abilities, damage...

<!-- TODO
Check WIO if this file is needed
The second file `XcomMilitiaGearWIOGlobal.ini`, allow for the customisation of the addon's behaviour.
-->

## Beam Grenade Launcher : Minor
[Beam Grenade Launcher](https://steamcommunity.com/sharedfiles/filedetails/?id=1181681128)

The first file `XComMilitiaGearBeamLauncherWeapons.ini`, set up the statistics used by the weapon, such as aim, abilities, damage...

## Tier III Grenades : Major -- GRENADES
[Tier III Grenades](https://steamcommunity.com/sharedfiles/filedetails/?id=1125206042)

The first file `XComMilitiaGearTier3Grenades.ini`, set up the statistics used by the tier 3 grenades, such as damage, sound and such...

The second file `XcomMilitiaGearTier3GrenadesGlobal.ini`, allow for the customisation of the addon's behaviour (such as creating tier 3 claymore and such).

## Superior Explosives : Major -- GRENADES
[Superior Explosives](https://steamcommunity.com/sharedfiles/filedetails/?id=2286909473)

The first file `XComMilitiaGearTier3Grenades.ini`, set up the statistics used by the tier 3 grenades, such as damage, sound and such...

The second file `XcomMilitiaGearTier3GrenadesGlobal.ini`, allow for the customisation of the addon's behaviour (such as creating tier 3 claymore and such).

## Frost Munitions : Minor
[Frost Minutions](https://steamcommunity.com/sharedfiles/filedetails/?id=2262682879)

The first file `XComMilitiaGearFrostMunitions.ini`, set up the statistics used by the munitions added by the mod, such as damage and other statistics...

The second file `XcomMilitiaGearFrostMunitionsGlobal.ini`, allow for the customisation of the addon's behaviour (such as creating tier 3 frost bomb (if using [Superior Explosives](#superior-explosives--major----grenades))).

## [WOTC] Iridar's Armor Overhaul : Major -- ARMOUR
[WOTC Iridar's Armor Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=2268770257)

The first file `XcomMilitiaGearIriArmorOverhaul.ini` set up the statistics used by the amours changed by the mod, such as HP and ablative HP.

The second file `XcomMilitiaGearIriArmorOverhaulGlobal.ini` set up the boolean used (does the militia armor is different than the soldier armor (for engineering)

## Notes and other Questions
### Grenade Scatter
[Grenade Scatter](https://steamcommunity.com/sharedfiles/filedetails/?id=2025928724)

This mod is compatible, as the grenades created in both Militia Gear main and the Grenades addons use the standard throw grenade ability and have the grenade category (note that the AI won't take that into account).

### Tier III grenades & Superior Explosives

Both mods do similar things, but there are differences

Namely, Superior Explosives has
> - New yellow chevron icon for tier 3 grenades to be more consistent with TLE
> - Added tier 2 & tier 3 versions of Proximity Mine and Flashbang Grenade

This mean that the Tier III grenades addon does not possess such grenades.

### [WOTC] Iridar's Vest and Plating Overhaul
[\[WOTC\] Iridar's Vest and Plating Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=2086473567)

This mod works out of the box with Militia Gear, Militia Items and Militia Accesories, as the vest added by my mods use the vanilla vest type. This can be changed in the config.
