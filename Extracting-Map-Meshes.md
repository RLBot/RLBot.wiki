## Prerequisites

* 64-bit Windows
* Rocket League
* [U-Model](https://www.gildor.org/en/projects/umodel#files)
* [Blender 2.9+](https://www.blender.org/)
* [Blender .psk addon](https://github.com/Befzz/blender3d_import_psk_psa)
* Basic programming knowledge

## Overview

1. Opening U-Model the right way
2. How to identify a map
3. Extracting a map
4. Identifying collision files
5. Importing to Blender
6. Converting object to binary data

## Opening U-Model the right way

Create a bat file called `umodel.bat`, and save this to it:

```bat
umodel.exe -game=rocketleague -path="C:\Program Files (x86)\Steam\steamapps\common\rocketleague\TAGame\CookedPCConsole"
```

Depending on where you saved U-Model, you may have to use `cd` before that to get to it:

```bat
cd C:\Program Files (x86)\umodel_win32
umodel.exe -game=rocketleague -path="C:\Program Files (x86)\Steam\steamapps\common\rocketleague\TAGame\CookedPCConsole"
```

Use this bat file that you create to launch U-Model whenever you need to use it.

If you have Rocket League install through Epic Games, use this path instead: `C:\Program Files\Epic Games\rocketleague\TAGame\CookedPCConsole`

WARNING: Be sure to use the 32-bit version of U-Model! You're safe as long as you don't change `umodel.exe` to `umodel_64.exe`. Some assets will refuse to load, if you do.

## How to identify a map

In the top-left-ish corner, there's space for you to filter all the files. If you type in `_P.upk`, you will get a list of all of the maps.

If you're looking for a map, filter by `MapImage`. You can double-click on a file to view a preview of the map with a similar name. Press the key `O` (or go top left -> File -> Open package) to get back to the menu with all of the files.

## Extracting a map

In this example, I will be using `Stadium_P.upk` - otherwise known as DFH Stadium.

Right-click on the map you want to export, click `Export`, and all of the map data will be extracted for you.

All files are extracted to the `UmodelExport` folder in whatever folder you saved U-Model to. For me, this is `C:\Program Files (x86)\umodel_win32\UmodelExport`.

## WIP

## Converting the object to binary data

```python
