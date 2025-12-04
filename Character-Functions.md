The mod features a couple of character functions:

### `isModdedCharacter`
 A method of checking if a character is a modded one that is less prone to `NullPointerException`.
```java
boolean isModdedCharacter(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum

### `findModdedCharacter`
Finds a modded character by their `PlayerClass` enum. This method is similar to `BaseMod.findCharacter` but returns a `CustomPlayer` object instead (or `null` if no character could be found).
```java
CustomPlayer findModdedCharacter(AbstractPlayer.PlayerClass playerClass)
```
- `playerClass` - the character's `PlayerClass` enum
