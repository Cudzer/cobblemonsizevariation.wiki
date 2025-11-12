There are currently 2 different method of sizing available in the mod:

- Basic
- Gen9

Any of the values in these sizers can be changed to whatever suits your needs. The only constraints are that there must be **at least 1 size defined** in the list and any defined sizes must **fall within the minimum and maximum values** defined for the sizer.

## Basic sizing
This sizer will simply take a random value between the minimum and maximum size modifiers and sets that value to the scale of the Cobblemon.

### Default Config
```
{
  "name": "basic",
  "minSizeModifier": "0.2",
  "maxSizeModifier": "2.0",
  "sizes": [
    {
      "name": "Tiny",
      "min": "0.2",
      "max": "0.5",
      "color": "#1b88cc"
    },
    {
      "name": "Small",
      "min": "0.51",
      "max": "0.9",
      "color": "#1bcc9a"
    },
    {
      "name": "Average",
      "min": "0.91",
      "max": "1.2",
      "color": "#ffffff"
    },
    {
      "name": "Big",
      "min": "1.21",
      "max": "1.6",
      "color": "#e6ff2b"
    },
    {
      "name": "Large",
      "min": "1.61",
      "max": "1.9",
      "color": "#f07426"
    },
    {
      "name": "Huge",
      "min": "1.91",
      "max": "2.0",
      "color": "#f21800"
    }
  ]
}
```

## Gen9 sizing
This sizer attempts to replicate the sizing that's used in the 9th generation of Pokemon games.

The sizer will randomly choose a value between 0 and 255 and run it through the following formula to get the size for the Cobblemon:

`minSizeModifier + (randomValue/255) * (maxSizeModifier - minSizeModifier) = chosenSizeValue`

### Default Config

```
{
  "name": "gen9",
  "minSizeModifier": "0.2",
  "maxSizeModifier": "2.0",
  "sizes": [
    {
      "name": "XXXS",
      "min": "0",
      "max": "0",
      "color": "#1b88cc"
    },
    {
      "name": "XXS",
      "min": "1",
      "max": "24",
      "color": "#1b88cc"
    },
    {
      "name": "XS",
      "min": "25",
      "max": "59",
      "color": "#1b88cc"
    },
    {
      "name": "S",
      "min": "60",
      "max": "99",
      "color": "#1bcc9a"
    },
    {
      "name": "M",
      "min": "100",
      "max": "155",
      "color": "#ffffff"
    },
    {
      "name": "L",
      "min": "156",
      "max": "195",
      "color": "#e6ff2b"
    },
    {
      "name": "XL",
      "min": "196",
      "max": "230",
      "color": "#f21800"
    },
    {
      "name": "XXL",
      "min": "231",
      "max": "254",
      "color": "#f21800"
    },
    {
      "name": "XXXL",
      "min": "255",
      "max": "255",
      "color": "#f21800"
    }
  ]
}
```