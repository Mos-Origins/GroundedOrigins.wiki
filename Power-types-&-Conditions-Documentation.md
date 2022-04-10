# **Power-types & Conditions Documentation**
This mod adds one new power type and entity condition so far! You can freely use them in whatever way you'd like. You can visit the [official Origins documentation](https://origins.readthedocs.io/en/latest/) if you don't know how to use whats documented here properly, or visit our [discord](https://discord.gg/sWVexFEWNZ)


***


# **Cube Check** (FORGE ONLY)
This is both a power-type _and_ entity condition; the power is just used as a utility. This serves effectively as a very optimized alternative to the `origins:block_in_radius` entity condition, which as of version 1.3.1.13 of the Origins Forge port is extremely unoptimized and thus unusable. Instead of having a variable shape, this exclusively just checks a cube around the player.

## **Power**
The `grounded_origins:cube_check` power is used to look for certain blocks in a cube-shaped radius around the player. It's ideal use is to check for all blocks around the player in just one move, as opposed to having the `block_in_radius` condition run that check seperately for each instance of the condition. The `grounded_origins:cube_check` entity condition can hook onto what this power checks. Yes, they both have the same name, but are seperate things. 

Here's an example, with the power file named as `block_lookup` in the `my_origin` namespace: 
```json
{
    "type": "grounded_origins:cube_check",
    "hidden": true,
    "interval": 20,
    "radius": 20,
    "entries": [
        {
            "name": "flowers",
            "tag": "minecraft:flowers",
            "comparison": ">=",
            "compare_to": 15
        },
        {
            "name": "spore_blossom",
            "tag": "grounded_origins:moth/spore_blossom",
            "comparison": ">=",
            "compare_to": 1
        }
    ]
}
```
- `interval` is the rate, in ticks, which blocks around the player's `radius` value is checked. This shouldn't go under 20 ticks; 1 second.
- `radius` is the radius of blocks that are checked around the player.
- `entries` is an array of checks that will be accessed by the `grounded_origins:cube_check` entity condition
  - `name`: A name that will be used to access the entry's index in a condition. The name shouldn't matter as long as it meets the json string conventions.
  - `tag`: A block-tag that you want to be checked
  - `comparison`: A String which specifies how the `compare_to` value should be compared, like an "if". [Here's a list of comparison strings.](https://origins.readthedocs.io/en/latest/types/data_types/comparison/)
  - `compare_to`: The amount of blocks you want for your condition to be met, with respect to your `comparison` String.

## **Condition**
Now that you've made the power, you can now use its entries for your `grounded_origins:cube_check` entity condition(s).

Here's how the condition should look like:
```json
{
    "type": "grounded_origins:cube_check",
    "power": "my_origin:block_lookup",
    "name": "flowers",
    "range": 15
}
```
- `power`: Your power that you'll access block-tag check entries from. In this case from the power example, it would be `my_origin:block_lookup`
- `name`: The name of the entry you want to check/access
- `range`: The max cubic radius that your condition will be met with.
  - This is different from the `radius` field in the power, as that literally checks for blocks in its entries. This just checks if its close enough **_in_** the condition.
  - Its value should be an integer from 1 to your radius value.
  - If set to a negative number like -1, the value will actually be the `radius` value from your power.

## **My Usage/More Examples**
This is used for the Moth origin from v1.1.2 and onwards on the Forge version of this mod, because of the intense lag you'd experience with the `block_in_radius` condition in the Origins Forge port.

This is used as a power in `block_lookup` [here](https://github.com/Mos-Origins/GroundedOrigins/blob/forge/1.18.1/src/main/resources/data/grounded_origins/powers/moth/block_lookup.json), and as a condition in [Phototactic](https://github.com/Mos-Origins/GroundedOrigins/blob/forge/1.18.1/src/main/resources/data/grounded_origins/powers/moth/phototactic.json#L22) and [Pollinator](https://github.com/Mos-Origins/GroundedOrigins/blob/500df029d8b15e6b4db6bf76d135c44caf23ee3c/src/main/resources/data/grounded_origins/powers/moth/pollinator.json#L35)


***

