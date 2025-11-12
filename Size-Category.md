**Note: This feature requires the mod to be installed on the client**

There is a size category shown in the Cobblemon 

Party and PC screens. This will show just above the UI render of the Cobblemon. There are different definitions for the basic and gen9 sizers. The "basic" sizer default size categories that are defined are as follows:
***
Name | Size Range | Color
-- | -- | --
Tiny | 0.2 - 0.5 | #1b88cc
Small | 0.51 - 0.9 | #1bcc9a
Average | 0.91 - 1.2 | #ffffff
Big | 1.21 - 1.6 | #e6ff2b
Large | 1.61 - 1.9 | #f07426
Huge | 1.91 - 2.0 | #f21800

***

**Name**: The text that will be shown in the UI

**Size Range**: The size range that defines what text should be shown in the UI

**Color**: The color of the text in hexidecimal format

These are all entirely configurable via the appropriate size algorithm file and you can have as many or as few defined as you would like. The only condition is that the size range that you define for each category must fall inside the defined min and max size modifiers for the basic sizer and between 0 and 255 for the gen9 sizer.

### Basic sizer example
If **minSizeMultiplier** = 0.5 and **maxSizeMultiplier** = 1.2 then the smallest size category should have a low range of 0.5 and the biggest size category should have a high rage of 1.2.

<!--StartFragment-->
Name | Size Range | Color
-- | -- | --
Small | "0.5" - "1" | #1b88cc
Big | 1.01 - 1.2 | #1bcc9a
