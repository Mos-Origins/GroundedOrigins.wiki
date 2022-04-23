<p align="center">
  <img src="https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/.github/assets/deer_icon_large.png?raw=true"/>
</p>


***


# **Description/Overview**
_The cloven-hoofed inhabitant of the forests, and the fastest prey of the wilds._


***


# **Vegetarian**
_"You can't digest any meat."_

- You're prevented from consuming anything food inside of the `origins:meat` tag (any meat food)
  - **Conditions:**
  - Food item _**NOT**_ in `origins:ignore_diet` tag

***


# [**Forest Native**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/forest_native.json)
_"You were born in the land of bark and leaves. The serenity of your lands provides you with a swift step and a natural regenerative ability."_

- You gain Speed I and Regeneration I
  - **Conditions:**
  - Must be in `forest` biome category: `minecraft:birch_forest, minecraft:dark_forest, minecraft:flower_forest, minecraft:forest, minecraft:grove, minecraft:old_growth_birch_forest` 
  - _OR_
  - Must be in biome with temperature 0.6
  - _OR_
  - Must be in biome with temperature 0.7


***


# [**Berry Good**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/berry_good.json)
_"Berry-related foods and drinks provide addtional nourishment. Berry bushes are also much easier to maneuver."_

**Ability 1:**
- You gain 5 more food from Sweet Berries or foods with the ['grounded_origins:deer/berry_foods'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/tags/items/deer/berry_foods.json) tag
- You gain 6 more saturation from Sweet Berries or foods with the ['grounded_origins:deer/berry_foods'](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/tags/items/deer/berry_foods.json) tag

**Ability 2:**
- You're immune to a Berry Bushes' thorns 


***


# [**Oh Deer!**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/oh_deer.json)
_"You can make a great escape when your vitality is low."_

- You gain the Speed III effect
  - **Conditions:**
  - Health is less than or equal to 4


***


# [**Lightweight**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/lightweight.json)
_"You have 8 hearts."_


***


# [**Springed Step**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/springed_step.json)
_"Your natural elasticity allows for a higher jump while galloping."_

You can jump a bit over two blocks while sprinting.

***


# [**Hooved Grace**](https://github.com/Mos-Origins/GroundedOrigins/blob/fabric/1.18/src/main/resources/data/grounded_origins/powers/deer/hooved_grace.json)
_"Your hooves absorb half the trauma of any fall."_

- You take 50% less damage from:
  - Falling
  - Flying into walls (Elytra)