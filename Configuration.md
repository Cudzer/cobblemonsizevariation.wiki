The mod has a main configuration file with the following fields:

`sizeModificationChance `

This controls how often a Pokemon will change size when spawning. The default value for this field is 0.5 (50% chance for a size change to happen)

`preventShoulderMountSize`  

This field prevents a Pokemon from mounting on a shoulder when the scale of the Pokemon is larger than the specified value. This defaults to 1.5x scale. This is available to prevent very large Pokemon from being on shoulders because it is quite strange looking.

`preventRidingMinSize`

The minimum size that you can ride a Pokemon. Default value is 0.3. You get set this to below the min sizing value and it will never be applied

`preventRidingMaxSize`

The maximum size that you can ride a Pokemon. Default value is 1.8. You get set this to above the max sizing value and it will never be applied

`sizeAlgorithm`

The size algorithm to use when sizing a Pokemon. All available algorithms are available in the sizes/ directory.

`permissions`

The permissions levels needed to run the commands in the mod. See more in the [Permissions](https://github.com/Cudzer/cobblemonsizevariation/wiki/Commands#permissions) section.

`biasSizeTowardAverage`

If true, the sizes that are generated for each pokemon will always be closer to the average of the min and max values. This makes regular sized pokemon more common and tiny and huge pokemon more rare.

`enableEssenceRecipes`

When this value is enabled, the items for changing the size of Pokemon are craftable. This means that the crafting recipes will be enabled in the world and anyone can craft them. This defaults to **false** (This is just to make sure that if server owners don't want people to change the size of their Pokemon by default, they can't, and the owners can provide a way to obtain the items separately)