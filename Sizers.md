There are currently 2 different method of sizing available in the mod:

- Basic
- Gen9

### Basic sizing
This sizer will simply take a random value between the minimum and maximum size modifiers and sets that value to the scale of the Cobblemon.

### Gen9 sizing
This sizer attempts to replicate the sizing that's used in the 9th generation of Pokemon games.

The sizer will randomly choose a value between 0 and 255 and run it through the following formula to get the size for the Cobblemon:

`minSizeModifier + (randomValue/255) * (maxSizeModifier - minSizeModifier) = chosenSizeValue`