In your bot's config file you can set your bot's display name. You can have a name of max 31 characters. If your name is too long or there is duplicates that is handled in the framework.

Example (bot .cfg file):
```
[Locations]
# Path to loadout config. Can use relative path from here.
looks_config = ./appearance.cfg

# Path to python file. Can use relative path from here.
python_file = ./python_example.py

# Name of the bot in-game
name = PythonExampleBot
```

The field `looks_config` which should point to an appearance file. An appearance.cfg file could look like this:

```
[Bot Loadout]
team_color_id = 27
custom_color_id = 75
car_id = 23
decal_id = 307
wheels_id = 1656
boost_id = 0
antenna_id = 287
hat_id = 0
paint_finish_id = 1978
custom_finish_id = 1978
engine_audio_id = 0
trails_id = 0
goal_explosion_id = 1971

[Bot Loadout Orange]
team_color_id = 1
custom_color_id = 1
car_id = 23
decal_id = 0
wheels_id = 818
boost_id = 0
antenna_id = 287
hat_id = 0
paint_finish_id = 266
custom_finish_id = 266
engine_audio_id = 0
trails_id = 0
goal_explosion_id = 1971
```

## Colors

**NOTE:** The following images are outdated but everything here is still correct.

`team_color_id` follows these colors for blue (team 0) with top left color being index 0 increasing as you go right:

![](https://i.imgur.com/HM2Jhi8.png)

Same applies to orange (team 1) colors:

![](https://i.imgur.com/aRBNqLZ.png)

`custom_color_id` is the accents:

![](https://i.imgur.com/FDIxNrC.png)

## Item IDs
Item IDs can be found [here](https://github.com/RLBot/RLBot/wiki/Item-IDs).