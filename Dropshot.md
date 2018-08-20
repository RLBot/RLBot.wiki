As of August 19. 2018 the RLBot framework officially supports Dropshot with access to locations and states of floor tiles. This page contains information and useful values related to the Dropshot game mode.

### Floor Tiles
There are 140 tiles in total.
Locations and owning team can be found in the agent's FieldInfo as GoalInfo objects. In Python `self.get_field_info().goal_infos` will be a list of the floor tiles with following attributes:

```
table GoalInfo {
  team_num:int;
  location:Vector3;
  direction:Vector3;
}
```

The current state of the tiles are provided by the GameTickPacket as `packet.dropshot_tiles`. Each tile has a `tile_state` attribute, which is an integer describing its state:

- 0: Unknown
- 1: Filled
- 2: Damaged
- 3: Open

The tiles will be sorted the same way in FieldInfo and GameTickPacket so indices match.

### Ball
The ball has three phases: normal, charged, super charged. RLBot does not currently provide a way to find out which phase the ball is in. We also don't know what conditions cause the ball to enter the next phase.

You can tell which team last hit the ball by checking the `packet.game_ball.latest_touch` object. See [Input and output](https://github.com/RLBot/RLBotPythonExample/wiki/Input-and-Output-Data) for more.

### Spawning
Spawn locations seem to be the same as soccer (note: untested). In soccer the spawn locations are:

- front corner: (2048, 2560)
- back corner: (256, 3840)
- back center: (0, 4608)

Mirror the coordinates to get all 10 possible.

You always spawn with 100 boost

### Boost regeneration
In Dropshot you regenerate boost at a rate of 10 boost/sec. However, you do not regen boost while boosting.

# Unknown
Here is a list of things we don't know yet. Feel free to help us out and update this page.

- Ball phases - What phase is the ball in?
- Ball phases - What causes the ball to enter the next phase?
- Tile sizes - How big are they?
- Damage - How hard does the ball need to hit the tiles to actually damage them?
- Kickoff ball start velocity - Can be read from packet when kickoff happens, but could be good to know