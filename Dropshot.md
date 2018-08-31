As of August 19. 2018 the RLBot framework officially supports Dropshot with access to locations and states of floor tiles. This page contains information and useful values related to the Dropshot game mode.

To make RLBot start a Dropshot game you have to set the following values in `rlbot.cfg`:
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

The tiles are hexagonal in shape. The distance between centres is 664 uu (except for the middle of the map which has half tiles separated by a neutral 256 uu wide strip. The image below shows the relative dimensions of a Dropshot tile, with (x,y,z).

<img src="https://imgur.com/PPfM7tW.png" alt="A Dropshot tile's dimensions" />

The tiles are layed out in rows of 7,8,9,10,11,12,13 |middle| 13,12,11,10,9,8,7. Where tile 0 is in the blue corner (back left if you are on blue team) and tile 139 is in an orange corner (back left if you are on the orange team).

The location of the tiles is shown in the table below (to 3 significant figures).
![Coordinates of Dropshot tiles](https://i.imgur.com/x0OkY5c.png)

Note that the tiles on the boundaries are not complete - the rounded base of the walls overlaps the tiles to varying degrees (approximately 30-40% of the tile is overlapped, and the tile centrepoints are always visible). 

## Ball

**Note:** The DropshotBalInfo is not implemented yet. All variable names written below are extracted from the real game, for the variables in the framework please check [Input and output](https://github.com/RLBot/RLBotPythonExample/wiki/Input-and-Output-Data)

The GameTickPacket contains Dropshot info about the ball. It can be found in the DropshotBallInfo object at `packet.game_ball.dropshot_info` which contains the variables: `absorbedForce`, `damageIndex`, and `forceAccumRecent`.

The ball has three phases. The current phase is the variable `damageIndex` where:
- 0: Normal
- 1: Charged
- 2: Super Charged

The ball gains charge as it is hit by cars. When a car exerts a force on the ball, the ball charges up equal to the magnitude of the force. The ball enters the next phase when it reaches a certain threshold:
* Charged: somewhere between 2401.97 and 2691.66 force absorbed
* Super Charged: somewhere between 10801.5 and 11778.2 force absorbed

The current amount of force absorded is the `absorbedForce` variable.

However, a hit does not always charge the ball. To make the ball charge up, the impact must be at least 500, otherwise the ball will not charge at all. Furthermore, when the ball gets hit, it will temporarily accept less force. The variable `forceAccumRecent` stores the accumulated absorded force, but with a maximum of 2500. The ball will at most absorb `2500-forceAccumRecent` on a hit, which prevents players from charging the ball too quickly. To make sure you can charge the ball again later, the `forceAccumRecent` variable decays over time at a rate of 2500 per second. This means you can at most charge the ball with 2500 every second.

*Example: if you hit the ball with an impact of 2000 uu/s at t=0, and you hit the ball again with a force of 2000 uu/s at t=0.5, the `forceAccumRecent` has decayed by 1250 and will be 750 when you hit the ball the second time, and therefore the ball will not accept more than 1750 energy, which means 250 energy gets lost.*

The ball's charge is reset, whenever it damages a floor tile owned by the opponent of whoever last touched the ball. To make damage the ball must hit the tile with a velocity of 250 uu/s or more perpendicular to the surface of contact. The side of a tile can only be hit if there's an open tile next to it, so usually the ball will hit the top of the tiles, and in those cases only the Z velocity matters, and must be 250 uu/s or more to make damage. There is also must have passed 0.2 seconds since the last time the ball damaged a tile.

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