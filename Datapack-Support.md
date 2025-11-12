Support for defining Pokemon or groups of Pokemon with custom sizes. These sizes will be applied for the Pokemon regardless of the sizer being used.

The files should be put under the following structure in your datapack:

`data/cobblemonsizevariation/custom_sizes/`

The custom size file is structured as follows:

```
{
  "species": [
    "bulbasaur",
    "weedle"
  ],
  "minSize": 0.1,
  "maxSize": 10.0
}
```

* The species list can be as little as one pokemon or as many as you like.
* The min and max size can be lower and higher than the values defined in the other sizers. For example, the max size above is 10.0 instead of 2.0
* Currently the custom sizes won't work with the pokesizer command. A fix for this will come in the future.