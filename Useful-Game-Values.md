Rocket League is made in Unreal Engine, which means any dimensions will be in unreal units (uu).

**WARNING: Values based on old data format.** Note that in the current format, the X axis is backwards from what you see here (i.e. it's not the normal cartesian layout)

### Basic Dimensions
Rocket League uses a coordinate system (X,Y,Z), where Z is upwards. Note also that **negative Y is towards Blue's goal (team 0)**.

* Floor: 0
* Center field: (0, 0)
* Side wall: 4096
* Back wall: 5120
* Ceiling: 2044
* Goal height: 642.775
* Goal center-to-post: 892.755

### Full Boost Coordinates
The center of the field is (0, 0) so mirror these coordinates to get all 6:
* Midfield: (3584, 0)
* Corner: (3072, 4096)

The coordinates of the 34 boost pads (in the order that RLBot uses):

```
[    0.0, -4240.0, 70.0]
[-1792.0, -4184.0, 70.0]
[ 1792.0, -4184.0, 70.0]
[-3072.0, -4096.0, 73.0]
[ 3072.0, -4096.0, 73.0]
[- 940.0, -3308.0, 70.0]
[  940.0, -3308.0, 70.0]
[    0.0, -2816.0, 70.0]
[-3584.0, -2484.0, 70.0]
[ 3584.0, -2484.0, 70.0]
[-1788.0, -2300.0, 70.0]
[ 1788.0, -2300.0, 70.0]
[-2048.0, -1036.0, 70.0]
[    0.0, -1024.0, 70.0]
[ 2048.0, -1036.0, 70.0]
[-3584.0,     0.0, 73.0]
[-1024.0,     0.0, 70.0]
[ 1024.0,     0.0, 70.0]
[ 3584.0,     0.0, 73.0]
[-2048.0,  1036.0, 70.0]
[    0.0,  1024.0, 70.0]
[ 2048.0,  1036.0, 70.0]
[-1788.0,  2300.0, 70.0]
[ 1788.0,  2300.0, 70.0]
[-3584.0,  2484.0, 70.0]
[ 3584.0,  2484.0, 70.0]
[    0.0,  2816.0, 70.0]
[- 940.0,  3310.0, 70.0]
[  940.0,  3308.0, 70.0]
[-3072.0,  4096.0, 73.0]
[ 3072.0,  4096.0, 73.0]
[-1792.0,  4184.0, 70.0]
[ 1792.0,  4184.0, 70.0]
[    0.0,  4240.0, 70.0]
```

Note: the pads with a z-component of 73.0 are the full-boost pads.

### Kickoff Spawn Locations
Mirror the coordinates to get all 10 possible:
* front corner: (2048, 2560)
* back corner: (256, 3840)
* back center: (0, 4608)

### Elevation of Objects at Rest
* Ball: 92.75 (its radius)
* Octane: 16.5

### Physics

* Gravity: 650 uu/s^2
* Max car speed: 2300 uu/s
* Regular speed, no boost: 1400 uu/s
* Ball coefficient of restitution: 60% (it loses 40% of the component of its velocity that's toward the surface)

### GooseFairy's Notes
https://docs.google.com/document/d/1SSRUvqkssi-DU4xKlckahS_Njlc64zZez0jbIhpG3l4/edit
