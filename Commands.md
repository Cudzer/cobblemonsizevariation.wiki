`/pokesizer` : allows for manually changing Cobblemon sizes in a party. The permission level values exist in the config. By default only admins can run the command. The arguments are defined as follows:

## Command definition:

`/pokesizer <player|self> [pokemon|slot] [size]|check`

## Command permutations

`/pokesizer <player|self>`

Randomly resizes the entire team for the specified player or yourself if "self" is used


`/pokesizer <player|self> [pokemon|slot]`

Resizes the specified pokemon or slot to a random size for the specified player or yourself if "self" is used


`/pokesizer <player|self> [pokemon|slot] [size]|check`

Resizes the specified pokemon or slot to the specified size for the specified player or yourself if "self" is used. The check parameter is used to return the actual scale modifier the pokemon has.


The self parameter exists to allow for servers to let certain players change the size of only their own Pokemon. The permission level for the **both player and self are by default permission level 2**.

### Permissions

The permissions for these commands are:

`cobblemonsizevariation.commmand.pokesizer `

`cobblemonsizevariation.commmand.pokesizer.self`