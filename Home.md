## **Welcome to the Grounded Origins wiki!**
This wiki is dedicated to a more descriptive look at all the Origins added by the mod, with all key-binds & conditions related to the Origins.

Keep in mind that when a "scale" change is mentioned, the default Minecraft "scale" is 1.

***

# **Mod Compatibility**
This Origins mod was created with compatibility in mind. The Deer's "Forest Native" ability, for example, uses biome temperatures to detect a forest biome.

Mod-pack authors can add to the tags I've created for further compatibility. You can easily do this using KubeJS or datapacks. Depending on the popularity of the mod, I may release KubeJS compatibility scripts in the future.

**Item tags:**
- ['grounded_origins:deer/berry_foods'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/items/deer/berry_foods.json)
  - Add more berry-related foods to this tag
  - Used by the Deer origin
- ['grounded_origins:penguin/seafood'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/items/penguin/seafood.json)
  - Add more fish-related foods to this tag
  - Used by the Penguin origin
- ['grounded_origins:moth/fibrous_foods'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/items/moth/fibrous_foods.json)
  - Add more items or blocks that you think may be edible to a Moth
  - Used by the Moth origin

**Block tags:**
- ['grounded_origins:moth/glowstone_lights'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/blocks/moth/glowstone_lights.json)
  - Add more Glowstone lighting blocks to this tag
  - Used by the Moth origin
- ['grounded_origins:moth/lanterns'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/blocks/moth/lanterns.json)
  - Add more Lantern lighting blocks to this tag
  - Used by the Moth origin
- ['grounded_origins:moth/pumpkin_lights'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/blocks/moth/pumpkin_lights.json)
  - Add more Pumpkin-related lighting blocks to this tag
  - Used by the Moth origin
- ['grounded_origins:moth/sea_lights'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/blocks/moth/sea_lights.json)
  - Add more Sea-related lighting blocks to this tag
  - Used by the Moth origin
- ['grounded_origins:moth/soul_lights'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18.1/src/main/resources/data/grounded_origins/tags/blocks/moth/soul_lights.json)
  - Add more Soul-related lighting blocks to this tag
  - Used by the Moth origin


***


# **Creating a Datapack**

It's rather simple to edit the data within this mod, or to even add to it, but that first requires the knowledge of how to create a datapack. If you want to edit powers, the origins themselves, or item/block tags, this guide should be able to get you started.

### Some general knowledge you may want to know:
- You can press F3 + H to see the item id of each item you hover over
- You can see everything that you can edit with a datapack [here](https://github.com/Mos-Origins/GroundedOrigins/tree/fabric/1.18.1/src/main/resources/data)

## **Workspace Set-up**

I would highly recommend you use [Visual Studio Code](https://code.visualstudio.com/) as your text editor/IDE. I would also recommend you install the [Prettify JSON](https://marketplace.visualstudio.com/items?itemName=mohsen1.prettify-json) extension.

You'll want to start by creating creating a world in Minecraft and navigating to the datapacks folder: `.minecraft/saves/New World/datapacks`. Create a new folder within the datapacks folder and name it whatever you'd like, I'm naming mine `test-pack`.

**1. Create the `pack.mcmeta` file**
- This file follows JSON formatting and rules
- It holds information on your datapack that will be displayed in the datapack selection screen. It's required for your datapack to be read by the game.

Your `pack.mcmeta` file should look something like this:
```json
{
    "pack": {
        "pack_format": 8,
        "description": "A demonstration datapack for the Grounded Origins Wiki"
    }
}
```
- The `pack_format` field is used to determine the Minecraft version your datapack was created for. You can find the value the corresponding Minecraft version [here](https://minecraft.fandom.com/wiki/Pack_format), but generally, the value will be the 2nd value of the 2nd version number of Minecraft. For 1.18, `pack_format` will be 8. 
- The `description` field is used to describe your datapack. You must give it a string.

**2. Create the `pack.png` file** (optional)
- This is the image that will be displayed for your datapack in the datapack selection screen.

**3. Create the `data` folder**
- This folder will contain every addition or edit that you make

Congratulations! You've succesfully completed the set-up towards a datapack.

## **Editing Tags**
Tags are a vanilla-Minecraft concept. They're quite easy to understand, so this is a great point to get you started on the various functionality within Grounded Origins.

Tags are essentially a list of items that can be used by parts of the game. In this case, the mod uses tags as a list of items and blocks for several powers. If you weren't aware, a power is an ability within an origin.

Here's a list of all tags that are registered by this mod and what













# **UNDER CONSTRUCTION**