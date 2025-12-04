In addition to some extra functions, the mod features a number of patches that fix some issues with BaseMod (mostly related to UI). Below are the short descriptions of each of the patches.

## AutoAddPreventUnlocks
***(This is an optional patch and can be turned off in the mod's config menu.)***

While this patch is active, custom cards added via `AutoAdd.cards()` will be marked as seen but not as unlocked.

## ColoredDeckScreenBar
With this patch, the color of the Deck Screen sorting bar for the Watcher as well as modded characters will now match the color of the bar from the Card Library instead of being simply gray.


## CustomModeCharLockFix
Prevents modded characters from being unlocked in Custom Mode if they are locked in Standard Mode.


## DeleteModdedCharPrefs
***(This is an optional patch and can be turned off in the mod's config menu.)***

While this patch is active, whenever a save slot is deleted, the preference files of modded characters for that same slot will be removed as well.

This prevents the Compendium and the Statistics menus from being unlocked instantly whenever a new profile is created in a slot that has any leftover preference files of modded characters from the previous profiles that used to be in that same slot.


## LockedUnknownTitles
A couple of patches that restore the missing "Locked" and "Unknown" card titles in the Card Library. They are present in the base game, but not when playing with mods.

### ReplaceRegularTitle
- If a card is locked or haven't been seen, replaces its regular title with "Locked" or "Unknown", respectively, like in the base game.

### TitleFontSizeFix
- Prevents the font size of the "Locked" and "Unknown" text from being affected by the font size of a custom card's regular title. *(This patch is only required for custom cards.)*


## RunHistoryRelicsFix
Removes colored outlines from modded relics in the Run History screen to match the relics from the base game.


## SaveSlotsPlaytimeFix
With this patch, the playtime counters from the Save Slots screen will now account for the extra playtime with modded characters.

In some cases, however, the timers won't update immediately:
1. You've enabled this mod for the very first time.
2. You've re-enabled the mod after playing some time without it.
3. You've switched between ModTheSpire and the base game.

To update the "stuck" timer for any particular save slot, switch to any other slot and then back to that original save slot.


## StatsScreenFixes
A group of patches that fix a number of issues with the Character Stats screen.

### "Overall: Cards Discovered":
- Cards of custom colors are now counted toward the total count.
- Prevents the counters from doubling whenever switching between save slots which is caused by duplicate entries in the `ToAdd` lists.

### "Overall: Cards Unlocked":
- Cards of custom colors are now counted toward both counts (unlocked / total).

### "Overall: Relics Discovered":
- Relics of custom colors are now counted toward the total count.

### "Overall: Relics Unlocked":
- Relics from custom unlock bundles are now counted toward both counts (unlocked / total).

### "Character: Cards Discovered":
- Prevents the counters from doubling whenever switching between save slots which is caused by the counting `Maps` not being flushed on reload. *(This bug affects only modded characters.)*

### "Character: Highest Score":
- The highest score is now properly updated instead of always staying at 0. Unfortunately, this fix cannot work retroactively. *(This bug affects only modded characters.)*

### CustomCharStatsVisibilityFix
- With this patch, the stats of modded characters will be hidden until they are unlocked, like it is for the base game characters. May not always work, since there is no universal agreement in the STS modding community on how to format character unlock keys.

### CharStatsPositionFix
- Removes any empty gaps between character stats caused by locked characters.
- Recalculates the bounds of the scroll bar to take into account locked modded characters. This prevents the bar from being able to scroll past the last unlocked character.
- Both of the above may not always work with locked modded characters.
