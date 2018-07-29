# Python
## Getting values from the packet

```python
def get_output(self, packet: GameTickPacket) -> SimpleControllerState:
    
    # You can get values out of the packet like this:
    x_location_of_first_car = packet.game_cars[0].physics.location.x;

```

## Sample game tick packet

```python
{
    'game_cars': [
        {
            'physics': {
                'location': {'x': 0.0, 'y': 0.0, 'z': 0.0},
                'rotation': {'pitch': 0.0, 'yaw': 0.0, 'roll': 0.0},
                'velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0},
                'angular_velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0}
            },
            'score_info': {
                'score': 350,
                'goals': 1,
                'own_goals': 0,
                'assists': 1,
                'saves': 0,
                'shots': 2,
                'demolitions': 0,
            },
            'is_demolished': False,
            'has_wheel_contact': True,
            'is_super_sonic': False,
            'is_bot': True,
            'jumped': False,
            'double_jumped': True,
            'name': 'Jupiter',
            'team': 0,
            'boost': 48.0
        },
        { ... }
    ],
    'num_cars': 2,
    'game_boosts': [
        {
            'is_active': True,
            'timer': 0.0
        },
        { ... }
    ],
    'num_boost': 36,
    'game_ball': {
        'physics': {
            'location': {'x': 0.0, 'y': 0.0, 'z': 0.0},
            'rotation': {'pitch': 0.0, 'yaw': 0.0, 'roll': 0.0},
            'velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0},
            'angular_velocity': {'x': 0.0, 'y': 0.0, 'z': 0.0}
        },
        'latest_touch': {
            'player_name': 'Beavis',
            'time_seconds': 120.63,
            'hit_location': {'x': 0.0, 'y': 0.0, 'z': 0.0},
            'hit_normal': {'x': 0.0, 'y': 0.0, 'z': 0.0}
        }
    },
    'game_info': {
        'seconds_elapsed': 405.12,
        'game_time_remaining': 34.88,
        'is_overtime': False,
        'is_unlimited_time': False,
        'is_round_active': True,
        'is_kickoff_pause': False,
        'is_match_ended': False
    }
}
```

## Constants
A few values are constant, like the locations of boosts and goals. Some of these can be found in the FieldInfo class. FieldInfo contains the following:

```
table FieldInfo {
  boost_pads:[BoostPad]; // These will be sorted according to (y * 100 + x), and BoostInfo will be provided in the same order.
  goals:[GoalInfo];
}

table GoalInfo {
  team_num:int;
  location:Vector3;
  direction:Vector3;
}

table BoostPad {
  location:Vector3;
  is_full_boost:bool;
}
```

In python you can retrieve this information by calling `get_field_info()` on the BaseAgent:

```python
class ExampleBot(BaseAgent):
    def initialize_agent(self):
        pass

    def get_output(self, packet: GameTickPacket) -> SimpleControllerState:
        # Constant values can be found the the FieldInfo:
        info = self.get_field_info()
        
        # Construct a list of all big boost pads
        big_pads = []
        for pad in info.boost_pads:
            if pad.is_full_boost:
                big_pads.append(pad)
```

## Documentation on what it means

You can find descriptions of the tricky values in this file:

https://github.com/RLBot/RLBot/blob/master/src/main/flatbuffers/rlbot.fbs

You will recognize some of the previous mentioned classes as tables. I.e. `packet.score_info` is a ScoreInfo table.