Your bot's appearance is defined in a config file pointed to by the field `looks_config` bot's config file.

Example:

```
[Bot Loadout]
# Name that will be displayed in game
name = Boten Anna
team_color_id = 6
custom_color_id = 15
car_id = 23
decal_id = 306
wheels_id = 382
boost_id = 65
antenna_id = 143
hat_id = 0
paint_finish_id = 273
custom_finish_id = 273
engine_audio_id = 0
trails_id = 0
goal_explosion_id = 0

[Bot Loadout Orange]
# Name that will be displayed in game
name = Boten Anna
team_color_id = 7
custom_color_id = 15
car_id = 23
decal_id = 306
wheels_id = 382
boost_id = 65
antenna_id = 143
hat_id = 0
paint_finish_id = 273
custom_finish_id = 273
engine_audio_id = 0
trails_id = 0
goal_explosion_id = 0
```

# Colors

**NOTE:** The following images are outdated but everything here is still correct.

`team_color_id` follows these colors for blue (team 0) with top left color being index 0 increasing as you go right:

![](https://i.imgur.com/HM2Jhi8.png)

Same applies to orange (team 1) colors:

![](https://i.imgur.com/aRBNqLZ.png)

`custom_color_id` is the accents:

![](https://i.imgur.com/FDIxNrC.png)

# Naming
You can have a name of max 31 characters.  If your name is too long or there is duplicates that is handled in the framework.

# Item IDs
Item IDs can be found [here](https://github.com/RLBot/RLBot/wiki/Item-IDs).