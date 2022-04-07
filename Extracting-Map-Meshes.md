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

WARNING: Be sure to use the 32-bit version of U-Model! You're safe as long as you don't change `umodel.exe` to `umodel_64.exe`. Some assets will refuse to load, if you do.

## WIP
