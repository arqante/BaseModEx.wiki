BaseModEx adds a number of new functions that can help with the unlocking process.

## Unlocking functions
### Unlocking a character
Unlocks a character by their `PlayerClass` enum. This function is similar to `UnlockTracker.hardUnlockOverride` but also removes the character from the `lockedCharacters` list. *(That list is checked by `UnlockTracker.isCharacterLocked`.)*
```java
void unlockCharacter(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### Unlocking bundles
With BaseModEx, you can now unlock either one bundle or all of them at once:
```java
void unlockAllBundles(AbstractPlayer.PlayerClass playerClass)
void unlockBundle(AbstractPlayer.PlayerClass playerClass, int unlockLevel)
```
- `playerClass` - the character's `PlayerClass` enum
- `unlockLevel` - the level of the bundle to be unlocked

### Unlocking everything
And if you want to unlock absolutely everything about a character, you can also use this function:
```java 
void unlockAllFor(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### More `unlock...` functions
This set of functions can unlock either a character, a card, or a relic with a `String` unlock key. These can be found in the game's preference files like `STSUnlocks`.
```java
void unlockCharacter(String unlockKey)
void unlockCard(String unlockKey) //same as UnlockTracker.unlockCard
void unlockRelic(String unlockKey)
void unlockByType(String unlockKey, AbstractUnlock.UnlockType unlockType)
```
- `unlockKey` - a `String` containing a relevant unlock key
- `unlockType` - you can choose between CARD, RELIC or CHARACTER to unlock any of them


## Locking functions
This group of functions allow you to "re-lock" already unlocked content. They function very similar to the unlocking methods but in reverse.

Each unlocking function listed above has its own "locking" counterpart:
```java
unlockCharacter(..) => lockCharacter(..),
unlockAllBundles(..) => lockAllBundles(..),
unlockByType(..) => lockByType(..), etc.
```


## Other functions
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

### `setUnlockProgressToMax`
Sets a character's unlock progress to their max level (usually 5).
```java 
void setUnlockProgressToMax(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `getMaxUnlockLevel`
Same as BaseMod.getMaxUnlockLevel but returns 5 for the base game characters.
```java
int getMaxUnlockLevel(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `getUnlocks`
Returns the contents of a character's unlock bundle as a `Map`. Each entry represents a mapping between a `String` unlock key and an unlock type (either a card or a relic unlock).
```java
Map<String, AbstractUnlock.UnlockType> getUnlocks(AbstractPlayer.PlayerClass playerClass, int unlockLevel)
```
- `playerClass` - the character's `PlayerClass` enum
- `unlockLevel` - the level of the unlock bundle
