# About
This is the configuration that is loaded by the bots
# Sections
- Rlbot Configuration
- Team Configuration
- Match Configuration
- Mutator Configuration
- Participant Configuration

## RLBot Configuration
This is used for misc configurations.  Currently contains
- extensions_path:  A path to the extension file used later on for extra game controlling needs

## Team Configuration
NOTE:  None of these take an effect currently
- Team Blue Color:  Changes Blue team color, use 0 to use default color
- Team Blue Name: Changes the Team name to use instead of 'Blue'
- Team Orange Color: Changes Blue team color, use 0 to use default color
-Team Orange Name: Changes the Team name to use instead of 'Orange'

## Match Configuration
- num_participants: The total number of cars that will be spawned into the match.
- game_mode: Possible values are
  - Soccer
- game_map: Possible values are
  - Mannfield

## Mutator Configuration

## Participant Configuration

### Participant config
Put the name of your bot config file here.  Only num_participants config files will be read!
Everything needs a config, even players and default bots.  We still set loadouts and names from config!

Example contents:
```
participant_config_0 = my_folder/my_bot.cfg
participant_config_1 = my_folder/other_bot.cfg
```

### Participant team

Example contents:
```
participant_team_0 = 0
participant_team_1 = 1
```

### Participant type
Example contents:
```
participant_type_0 = rlbot
participant_type_1 = rlbot
```

### Participant bot skill

Example contents:
```
participant_bot_skill_0 = 1.0
participant_bot_skill_1 = 1.0
```