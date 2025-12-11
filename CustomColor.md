## About `CustomColor`
A `CustomColor` object is simply an object that can hold all the properties that are required by BaseMod's `addColor` method.

In order to create a new `CustomColor`, though, you have to use the methods of the `CustomColor.Builder` class, or simply the `Builder`. Here's an example:
```java
CustomColor customColor = CustomColor.builder()
                                     .cardColor(CUSTOM_COLOR_ENUM)
                                     .bgColor(Color.GREEN)
                                     //...backColor, frameColor
                                     .attackBg("path-to-your-attackBg")
                                     //...skillBg, powerBg, etc.
                                     .build();
```
When building a `CustomColor`, you don't actually have to populate all the fields, instead you can use the various available setters, like `setBackColor`, for example, to change their value afterwards. However, it is still advised that you fill everything before passing the newly created `CustomColor` object to `addColor`.

To retrieve the value from a particular field, use the `get` methods of the class:
```java
Color frameColor = customColor.getFrameColor();
```

## More `Builder` functions
Building a new `CardColor` is a rather straightforward process, however, there are also a couple of extra functions that you may find useful.

### `copyFrom`
The first one allows you to copy all colors and paths that are associated with **an already registered** custom `CardColor` enum to the current `Builder` object. *(Reminder: Card colors are registered via the `addColor` method.)* 
```java
Builder copyFrom(AbstractCard.CardColor cardColor)
```
- `cardColor` - some registered custom `CardColor`
<br>

Here's a little example to better explain the concept:
```java
BaseMod.addColor(CardColor.SOME_COLOR, ...); //SOME_COLOR is now registered

CustomColor customColor = CustomColor.builder()
        .copyFrom(CardColor.SOME_COLOR)   //here we've copied powerBg, skillBg, etc.
        .cardColor(CardColor.OTHER_COLOR) //we should still change the enum itself
        .bgColor(Color.RED)               //we can tweak some other fields as well
        .build();

BaseModEx.addColor(customColor);
```
<br>

### `allColors`
The second function sets all the `Color` properties of the current `Builder` object to a single shared `Color`:
```java
Builder allColors(Color sharedColor)
```
- `sharedColor` - new shared color
<br>

Of course, you can always overwrite the shared color like this:
```java
CustomColor customColor = CustomColor.builder().cardColor(YOUR_ENUM)
                                     .allColors(Color.GREEN)
                                     .frameColor(Color.BLUE)
                                     //...
```

