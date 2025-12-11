## Adding new colors with `CustomColor`
BaseModEx introduces an alternative and, perhaps, more convenient way of adding new card colors - via `CustomColor` objects. Such objects can be passed to a new version of the `addColor` method that accepts them.

Creating a `CustomColor` object is very simple:
```java
CustomColor customColor = CustomColor.builder()
        .cardColor(YOUR_CUSTOM_ENUM)  //this is your CardColor enum
        .allColors(Color.GREEN)       //you can set all the Color fields to one single color
        .backColor(Color.BLUE)        //and overwrite individual colors
        .attackBg("some-path")
        //...skillBg, powerBg, etc.
        .build();

customColor.setPowerBg("other-path"); //or set the fields you haven't filled afterwards
BaseModEx.addColor(customColor);      //this is identical to BaseMod.addColor(...)
```
To learn more about the `CustomColor` class, go to [this page](https://github.com/arqante/BaseModEx/wiki/CustomColor).


## Replacing colors
These functions allow you to change specific card color properties that have already been registered with BaseMod via its `addColor` method. For example, you can replace a character's `skillBg` with the `replaceSkillBg` method, `frameColor` with `replaceFrameColor`, etc.

Here's how a typical replacement function looks like:
```java
void replaceBgColor(AbstractCard.CardColor cardColor, Color bgColor)
```
- `cardColor` - a modded character's `CardColor` enum
- `bgColor` - new background color

Refer to this BaseMod's [wiki page](https://github.com/daviscook477/BaseMod/wiki/Custom-Colors#api) for the full list of available properties.<br><br>

You can also replace all the color properties with one single color using this method:
```java
void replaceAllColors(AbstractCard.CardColor cardColor, Color sharedColor)
```
- `cardColor` - a modded character's `CardColor` enum
- `sharedColor` - new shared color

## Other functions
And here's this one extra function that returns the path to a modded character's `cardEnergyOrb` (used in card descriptions):
```java
String getCardEnergyOrb(AbstractCard.CardColor cardColor)
```
- `cardColor` - a modded character's `CardColor` enum