As of August 19. 2018 the RLBot framework officially supports Dropshot with access to locations and states of floor tiles. This page contains information and useful values related to the Dropshot game mode.

To make RLBot start a dropshot game you have to set the following values in `rlbot.cfg`:
```
game_mode = Dropshot
game_map = DropShot_Core707
```

## Tiles
There are 140 tiles in total.
Locations and owning team can be found in the agent's FieldInfo as GoalInfo objects. In Python `self.get_field_info().goals` will be a list of the floor tiles with following attributes:

```
table GoalInfo {
  team_num:int;
  location:Vector3;
  direction:Vector3;
}
```
Example: To access the location of tile 0 in Python, write: `self.get_field_info().goals[0].location`

To access the state of tile 0 in Python, write: `packet.dropshot_tiles[0].tile_state`. This is an integer which corresponds to:

- 0: Unknown
- 1: Filled
- 2: Damaged
- 3: Open

The tiles will be sorted the same way in FieldInfo and GameTickPacket so indices match.

The tiles are hexagonal in shape. The distance between centres is 664 uu (except for the middle of the map which has half tiles separated by a neutral 256 uu wide strip. The image below shows the relative dimensions of a dropshot tile, with (x,y,z).

<img src="https://imgur.com/PPfM7tW.png" alt="A dropshot tile's dimensions" />

The tiles are layed out in rows of 7,8,9,10,11,12,13 |middle| 13,12,11,10,9,8,7. Where tile 0 is in the blue corner (back left if you are on blue team) and tile 139 is in an orange corner (back left if you are on the orange team).

The location of the tiles is shown in the table below (to 3 significant figures).
![Coordinates of dropshot tiles](https://i.imgur.com/x0OkY5c.png)

Note that the tiles on the boundaries are not complete - the rounded base of the walls overlaps the tiles to varying degrees (approximately 30-40% of the tile is overlapped, and the tile centrepoints are always visible). 

## Ball
The ball has three phases: normal, charged, super charged. RLBot does not currently provide a way to find out which phase the ball is in (but it might in the future). We also don't know what conditions cause the ball to enter the next phase. However, we believe it gains charge (energy) as it is hit by cars. When a car exerts a force on the ball, the ball charges up equal to the magnitude of the force. The ball enters the next phase when it reaches a certain threshold:
* Charged: about 3,000-4,000 energy
* Super Charged: about 10,000-12,000 energy

The ball's charge is reset, whenever it damages a floor tile owned by the opponent of whoever last touched the ball. To make damage the ball must hit the tile with a velocity of 250 uu/s or more perpendicular to the surface of contact. The side of a tile can only be hit if there's an open tile next to it, so usually the ball will hit the top of the tiles, and in those cases only the Z velocity matters, and must be 250 uu/s or more to make damage.

You can tell which team last hit the ball by checking the `packet.game_ball.latest_touch` object. See [Input and output](https://github.com/RLBot/RLBotPythonExample/wiki/Input-and-Output-Data) for more.

At kickoff the ball is launched straight up into the air with a velocity of 1000 uu/s and reaches a height of about 847 uu in 1.54 seconds.

## Spawning
You always spawn with 100 boost.

Kickoff spawn locations are similar to soccer spawn locations, but not identical. In dropshot spawn locations are:

| Kickoff         | Blue                              | Orange                            |
|-----------------|-----------------------------------|-----------------------------------|
| Right corner    | loc: (-1867, -2379), yaw: 0.25 pi | loc: (1867, 2379), yaw: -0.75 pi  |
| Left corner     | loc: (1867, -2379), yaw: 0.75 pi  | loc: (-1867, 2379), yaw: -0.25 pi |
| Back right      | loc: (-256.0, -3576), yaw: 0.5 pi | loc: (256.0, 3576), yaw: -0.5 pi  |
| Back left       | loc: (256.0, -3576), yaw: 0.5 pi  | loc: (-256.0, 3576), yaw: -0.5 pi |
| Far back center | loc: (0.0, -4088), yaw: 0.5 pi    | loc: (0.0, 4088), yaw: -0.5 pi         |

| Demolished      | Blue                              | Orange                            |
|-----------------|-----------------------------------|-----------------------------------|
| Right corner    | loc: (-2176, -3408), yaw: 0.5 pi | loc: (2176, 3408), yaw: -0.5 pi  |
| Left corner     | loc: (2176, -3408), yaw: 0.5 pi  | loc: (-2176, 3408), yaw: -0.5 pi |

## Boost regeneration
In Dropshot you regenerate boost at a rate of about 10 boost/sec. However, you do not regen boost while holding down the boost button. When you release the button, there is a delay of about 1 second before you start gaining boost again.

# Unknown values
Here is a list of things we don't know yet. Feel free to help us out and update this page.

- Ball phases - Exactly how much force is required for the ball to enter new phases?