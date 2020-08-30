_If you are making a bot, some of these values are given in FieldInfo. You can find more information on that [here](https://github.com/RLBot/RLBot/wiki/Input-and-Output-Data-(current))_.

Rocket League is made in Unreal Engine, which means any dimensions will be in unreal units (uu).

# Basic Dimensions
**WARNING:** Note that, the X axis is left and it is not the normal Cartesian layout.  Also, yaw is zero at the positive x-axis and increases clockwise.  Trig functions work out as usual because the two reversed conventions cancel each other.

**Note:** For scratch divide the values by 32.

Rocket League uses a coordinate system (X,Y,Z), where Z is upwards. Note also that **negative Y is towards Blue's goal (team 0)**.

* Floor: 0
* Center field: (0, 0)
* Side wall: x=±4096
* Side wall length: 7936
* Back wall: y=±5120
* Back wall length: 5888
* Ceiling: z=2044
* Goal height: z=642.775
* Goal center-to-post: 892.755
* Goal depth: 880
* Corner wall length: 1629.174
* The corner planes intersect the axes at ±8064 at a 45 degrees angle

For wall lengths the curvature at the intersections are ignored.

<img src="https://imgur.com/IvjBEBl.png" width="600" />

# Boost Pads
Small boost pads:
* Hitbox is a cylinder, height of 165uu, radius of 144uu
* 28 in total.
* Gives 12 boost.
* Takes 4 seconds to refresh.

Big boost pads:
* Hitbox is a cylinder, height of 168uu, radius of 208uu
* 6 in total.
* Gives 100 boost.
* Takes 10 seconds to refresh.
* The pads with a z-component of 73.0 are the big pads. Mirror these coordinates to get all 6:
  * Midfield: (3584, 0)
  * Corner: (3072, 4096)

A car picks up a boost pad if car's position (not hitbox) enters the pad's hitbox. This interaction is different when cars are standing still (see the [Rocket Science video on boost pad hitboxes](https://www.youtube.com/watch?v=xgfa-qZyInw))

The coordinates of the 34 boost pads (in the order that RLBot uses):

<img src="https://i.imgur.com/Nj6XQkl.jpg" width="315" />

```
[    0.0, -4240.0, 70.0] (0)
[-1792.0, -4184.0, 70.0] (1)
[ 1792.0, -4184.0, 70.0] (2)
[-3072.0, -4096.0, 73.0] (3)
[ 3072.0, -4096.0, 73.0] (4)
[- 940.0, -3308.0, 70.0] (5)
[  940.0, -3308.0, 70.0] (6)
[    0.0, -2816.0, 70.0] (7)
[-3584.0, -2484.0, 70.0] (8)
[ 3584.0, -2484.0, 70.0] (9)
[-1788.0, -2300.0, 70.0] (10)
[ 1788.0, -2300.0, 70.0] (11)
[-2048.0, -1036.0, 70.0] (12)
[    0.0, -1024.0, 70.0] (13)
[ 2048.0, -1036.0, 70.0] (14)
[-3584.0,     0.0, 73.0] (15)
[-1024.0,     0.0, 70.0] (16)
[ 1024.0,     0.0, 70.0] (17)
[ 3584.0,     0.0, 73.0] (18)
[-2048.0,  1036.0, 70.0] (19)
[    0.0,  1024.0, 70.0] (20)
[ 2048.0,  1036.0, 70.0] (21)
[-1788.0,  2300.0, 70.0] (22)
[ 1788.0,  2300.0, 70.0] (23)
[-3584.0,  2484.0, 70.0] (24)
[ 3584.0,  2484.0, 70.0] (25)
[    0.0,  2816.0, 70.0] (26)
[- 940.0,  3310.0, 70.0] (27)
[  940.0,  3308.0, 70.0] (28)
[-3072.0,  4096.0, 73.0] (29)
[ 3072.0,  4096.0, 73.0] (30)
[-1792.0,  4184.0, 70.0] (31)
[ 1792.0,  4184.0, 70.0] (32)
[    0.0,  4240.0, 70.0] (33)
```
**NOTE:** Some boost pad locations varies from map to map. It is recommended to use the [FieldInfo](https://github.com/RLBot/RLBotPythonExample/wiki/Input-and-Output-Data#field-info), if you want to have the correct locations for any map.

# Spawn Locations
| Kickoff         | Blue                              | Orange                            |
|-----------------|-----------------------------------|-----------------------------------|
| Right corner    | loc: (-2048, -2560), yaw: 0.25 pi | loc: (2048, 2560), yaw: -0.75 pi  |
| Left corner     | loc: (2048, -2560), yaw: 0.75 pi  | loc: (-2048, 2560), yaw: -0.25 pi |
| Back right      | loc: (-256.0, -3840), yaw: 0.5 pi | loc: (256.0, 3840), yaw: -0.5 pi  |
| Back left       | loc: (256.0, -3840), yaw: 0.5 pi  | loc: (-256.0, 3840), yaw: -0.5 pi |
| Far back center | loc: (0.0, -4608), yaw: 0.5 pi    | loc: (0.0, 4608), yaw: -0.5 pi    |

| Demolished      | Blue                              | Orange                            |
|-----------------|-----------------------------------|-----------------------------------|
| Right inside    | loc: (-2304, -4608), yaw: 0.5 pi  | loc: (2304, 4608), yaw: -0.5 pi   |
| Right outside   | loc: (-2688, -4608), yaw: 0.5 pi  | loc: (2688, 4608), yaw: -0.5 pi   |
| Left inside     | loc: (2304, -4608), yaw: 0.5 pi   | loc: (-2304, 4608), yaw: -0.5 pi  |
| Left outside    | loc: (2688, -4608), yaw: 0.5 pi   | loc: (-2688, 4608), yaw: -0.5 pi  |

# Elevation of Objects at Rest
* Ball: 92.75 (its radius)
* Hybrid: 17.00
* Octane: 17.01
* Dominus: 17.05
* Breakout: 18.33
* Batmobile/Plank: 18.65

More information on car bodies [in this spreadsheet](https://onedrive.live.com/view.aspx?resid=F0182A0BAEBB5DFF!14583&ithint=file%2cxlsx&app=Excel&authkey=!ALu0cMkDZDoWOws) by HalfwayDead.

# Physics
**Conversion:** 1 uu = 1 cm
(e.g. 2778 uu/s = 100 km/h)

* Gravity: 650 uu/s^2
  * "Low" mutator: 325
  * "High" mutator: 1137.5
  * "Super High" mutator: 3250

## Ball
* Max speed: 6000 uu/s
  * "Slow" mutator: 1500
  * "Fast" mutator: 9000
  * "Super Fast" mutator: 15000
* Mass: 30.0 (unit is arbitrary)
* Coefficient of restitution: 60% (it loses 40% of the component of its velocity that's toward the surface)
* Maximum ball angular velocity: 6.0 radians/s

## Car
* Max car speed (boosting): 2300 uu/s
* Supersonic speed threshold: 2200 uu/s
* Max driving speed (Forward and backwards) with no boost: 1410 uu/s
* Car mass: 180.0 (unit is arbitrary)
* Boost consumption rate: 33.3/s
* Acceleration in the ground:
  * due to throttle: depends on velocity - https://samuelpmish.github.io/notes/RocketLeague/ground_control/#throttle
  * due to boost: 991.666 uu/s^2
  * due to braking (any amount): -3500.0 uu/s^2
  * due to slowing during zero-throttle coasting: -525.0 uu/s^2
* Jumping
  * Jumping results in acceleration towards the roof of your car, whatever its orientation. This only applies to the first jump, not the double jump
  * On the first physics tick, an instantaneous velocity increase of ~291.667 uu/s
  * As long as the button is held (up to 0.2s), continuous acceleration of ~1458.333374 uu/s^2 (not including gravity)
  * 1.25s after releasing the button, you can no longer do a second jump/dodge.
* Dodging
  * Dodging accelerates the cars towards it's roof
  * The acceleration is ~437 uu/s, when going straight up and accounting for gravity (this is actually 1.5x the instantaneous velocity increase on the first physics tick of a jump, and it works really well)
  * Video on how dodges work in RL: [youtube.com/watch?v=pX950bhGhJE](https://www.youtube.com/watch?v=pX950bhGhJE)
* Minimum and maximum rotation (in radians):
  * Pitch: [-pi/2, pi/2]
  * Yaw: [-pi, pi]
  * Roll: [-pi, pi]
* Maximum car angular acceleration:
  * Yaw: 9.11 radians/s^2
  * Pitch: 12.46 radians/s^2
  * Roll: 38.34 radians/s^2
* Maximum car angular velocity: 5.5 radians/s
* Turn radius: https://samuelpmish.github.io/notes/RocketLeague/ground_control/#turning. Python implementation:
```python
def turn_radius(v):
    if v == 0:
        return 0
    return 1.0 / curvature(v)

# v is the magnitude of the velocity in the car's forward direction
def curvature(v):
    if 0.0 <= v < 500.0:
        return 0.006900 - 5.84e-6 * v
    elif 500.0 <= v < 1000.0:
        return 0.005610 - 3.26e-6 * v
    elif 1000.0 <= v < 1500.0:
        return 0.004300 - 1.95e-6 * v
    elif 1500.0 <= v < 1750.0:
        return 0.003025 - 1.10e-6 * v
    elif 1750.0 <= v < 2500.0:
        return 0.001800 - 0.40e-6 * v
    else:
        return 0.0
```