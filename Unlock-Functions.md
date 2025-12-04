BaseModEx adds a number of functions that can help with the unlocking process:

### `convertToUnlockKey` 
```java
String convertToUnlockKey(AbstractPlayer.PlayerClass playerClass)
```
Converts a character's `PlayerClass` enum to their character unlock key.
These keys are strings that are used by the game's `UnlockTracker` to check if a character is locked (with `UnlockTracker.isCharacterLocked` to be specific).
Furthermore, whenever a character is being unlocked, their unlock key is also written to the `STSUnlocks` preference file.

In any case, this method assumes the key is formatted in the following way:
1. `DEFECT -> "Defect"`, `WATCHER -> "Watcher"`, etc.
2. `THE_CHAMP -> "Champ"`, `THE_COLLECTOR -> "Collector"`, etc.
3. `THE_SILENT -> "The Silent"` *(Silent is a special case)*

## Unlock by `PlayerClass`
### `unlockCharacter`
Unlocks a character by their `PlayerClass` enum. This is similar to `UnlockTracker.hardUnlockOverride` but also removes the character from the `lockedCharacters` list. *(`UnlockTracker.isCharacterLocked` checks that list.)*
```java
void unlockCharacter(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `unlockAllBundles`
Unlocks all unlock bundles of a character and marks their contents as seen. Additionally, sets the character's unlock progress to their max level (usually 5).
```java
void unlockAllBundles(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `unlockBundle`
Unlocks a character's unlock bundle and marks its contents as seen.
```java
void unlockBundle(AbstractPlayer.PlayerClass playerClass, int unlockLevel)
```
- `playerClass` – the character's `PlayerClass` enum
- `unlockLevel` – the level of the bundle to be unlocked

### `maxUnlockProgress`
Sets a character's unlock progress to their max level (usually 5).
```java 
void maxUnlockProgress(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `unlockAllFor`
And if you want to unlock absolutely everything for a character, you can also use this function:
```java 
void unlockAllFor(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

## Other functions
### `unlockByType`
Unlocks either a card, a relic, or a character by their string key.
```java
void unlockByType(String key, AbstractUnlock.UnlockType type)
```
- `key` – a `String` containing an unlock key
- `type` – the type of unlock

### `unlockRelic`
Unlocks a relic by its string key and marks it as seen. This method is basically a combination of `hardUnlockOverride` and `markRelicAsSeen` but with no checks and console messages.
```java
void unlockRelic(String key)
```
- `key` – a `String` containing a relic unlock key

### `getMaxUnlockLevel`
Same as BaseMod.getMaxUnlockLevel but returns 5 for the base game characters.
```java
int getMaxUnlockLevel(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum
