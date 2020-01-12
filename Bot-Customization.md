# GUI Customization
The easiest way to customize your bot appearance is via RLBotGUI. To bring up the appearance editor, click on the bot details icon and then click Edit Appearance.

[![Image from Gyazo](https://i.gyazo.com/efbebc5e6b35e0131d4ee0639fa2c67b.gif)](https://gyazo.com/efbebc5e6b35e0131d4ee0639fa2c67b)

[Video guide](https://www.youtube.com/watch?v=e9Puj6GU63I)

The GUI should automatically have the latest items (as soon as they are available in alphaconsole), it has a nice colorpicker for your team color and custom color and it lets you paint any paintable items. So you don't need to worry about item IDs, color IDs etc.

You can also click the greeen buttons to preview your loadout in-game instantly!

**Tip:** When previewing in-game and trying multiple loadouts, sometimes the camera will lose track of your car when it respawns. You can avoid this by cycling the camera with your mouse buttons *instead* of using the number keys. With this technique it should be possible to get into a camera mode like hard-attach and have it be stable as you look at different wheels, blue car vs orange car, etc.

# Manual Customization

In your bot's config file you can set your bot's display name. You can have a name of max 31 characters. If your name is too long or there is duplicates that is handled in the framework.

Example (`bot.cfg` file):
```
[Locations]
# Path to loadout config. Can use relative path from here.
looks_config = ./appearance.cfg

# Path to python file. Can use relative path from here.
python_file = ./python_example.py

# Name of the bot in-game
name = PythonExampleBot

# Optional: Location of a logo file to to show in RLBotGUI and tournament overlays. 400x300px preferred.
logo_file = ./logo.png
```

The field `looks_config` should point to an appearance file. An `appearance.cfg` file could look like this:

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
primary_color_lookup = [50, 0, 200]
secondary_color_lookup = [100, 100, 250]

[Bot Loadout Orange]
# Same as above, except it applies to the orange car
```

## Item IDs

The GUI appearance editor uses the latest items from AlphaConsole. You can manually find the IDs by searching in this list: https://github.com/AlphaConsole/AlphaConsoleElectron/blob/public/items.json

To see the items, you might want to browse at: https://rocket-league.com/items/

## Colors

There are two ways to specify your colors:
1. Use `team_color_id` and `custom_color_id` to index into the swatches (see images below).
2. Use `primary_color_lookup` and `secondary_color_lookup` to choose a swatch closest to the RGB value you provide.

In either case, you're limited to the same set of colors that can be selected in-game.

NOTE: The shade of the colors may not be correspond exactly with following pictures.

`team_color_id` are the primary color of the car. The top left color is index 0 increasing as you go right:

![](https://imgur.com/tBPEIiz.png)

![](https://imgur.com/ViODRT3.png)

`custom_color_id` is the secondary color, also called accent. These are identical for both teams:

![](https://imgur.com/RNRFuXR.png)

## Painted Items

You can use a number based on this list:
- 0 - None
- 1 - Red
- 2 - Green
- 3 - Black
- 4 - Blue
- 5 - Other Blue
- 6 - Brown
- 7 - Green
- 8 - Purple
- 9 - Pink
- 10 - Orange
- 11 - Grey
- 12 - White
- 13 - Yellow
- 14 - GoldMetal
- 15 - RoseGoldMetal
- 16 - WhiteGoldMetal
- 17 - BlackMetal
- 18 - PlatinumMetal

These are set in your appearance cfg file. Example:
```
[Bot Paint Blue]
car_paint_id = 12
decal_paint_id = 0
wheels_paint_id = 7	
boost_paint_id = 7
antenna_paint_id = 0
hat_paint_id = 0
trails_paint_id = 2
goal_explosion_paint_id = 0

[Bot Paint Orange]
...
```

# Bot Logos
Either put a file called logo.png in the same folder as your bot cfg, OR specify logo_file = ... in your bot cfg in the same section as python_file. Dimensions of 400x300 px are preferred. It will appear soon in RLBotGUI, and maybe on stream!

# Need inspiration?
[reddit.com/r/RLFashionAdvice](https://www.reddit.com/r/RLFashionAdvice/)
