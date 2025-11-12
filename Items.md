As of version 1.3.0 there are size changing items included in the mod. 

These items fall under 2 categories:
 * Set: The item will directly set the size of the Pokemon
 * Addition: The item will add or subtract a value to the current size of the Pokemon


By default there are no crafting recipes enabled for these items. There is a [configuration](https://github.com/Cudzer/cobblemonsizevariation/wiki/Configuration) field available to enable the recipes if you so wish. The reasoning for this is that, server owners would have full control over whether or not their players can manually edit the size of their Pokemon.

## Set Size Items

* Tiny Essence
    * This will set the size of the Pokemon to the current min value set in the sizer that is active in the mod (ie. if the basic sizer was being used with default values, this would set the Pokemon's size to 0.2)

* Normal Essence
    * This will always set the size of the Pokemon to 1.0. You can think of it as a reset size item.

* Huge Essence
    * This will set the size of the Pokemon to the current max value set in the sizer that is active in the mod (ie. if the basic sizer was being used with default values, this would set the Pokemon's size to 2.0)

## Addition Size Items

 * Shrink Essence
    * This will subtract 0.1 from the size of the Pokemon that it is used on. (ie. if the Pokemon's size is 0.8, using this item on it would make it 0.7)

* Growth Essence
    * This will add 0.1 to the size of the Pokemon that it is used on. (ie. if the Pokemon's size is 0.8, using this item on it would make it 0.9)