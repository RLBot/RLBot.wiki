# About
This is the configuration that is loaded by the bots
# Sections
- Rlbot Configuration:  Contains misc overall configuratoins
- Team Configuration:  Configurations at the team level
- Match Configuration:  Configurations for a specific match
- Mutator Configuration:  Mutators for a specific match
- Participant Configuration:  What participants are playing

## RLBot Configuration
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
- Match Length: Changes the length of the match default is 5 minutes
- Max Score: Changes the number of goals needed to win, 0 for unlimited (Currently disabled)
- Game Speed: 'Default', 'Slo-Mo' or 'Time Warp'  (currently disabled)
- Ball Max Speed: Sets max speed of the ball.  (currently disabled)
- Ball Type: 'Default', 'Cube', 'Puck' or 'Basketball'
- Ball Weight: 'Default', 'Super Light', 'Light' or 'Heavy'
- Ball Size: (currently disabled)
- Ball Bounciness: (currently disabled)
- Boost Amount: 'Default', 'Unlimited', 'Recharge (Slow)', 'Recharge (Fast)' or 'No Boost'
- Rumble: (currently disabled) 'None', 'Default', 'Slow', 'Civilized', 'Desctuction Derby' or 'Spring Loaded'
- Boost Strength: (currently disabled)
- Gravity: 'Default', 'Low', 'High' or 'Super High'
Demolish: 'Default', 'Disabled', 'Friendly Fire', 'On Contact' or 'On Contact (FF)'
Respawn Time: (currently disabled)

## Participant Configuration
- participant_config_NUMBER:  The path to a participant configuration
- participant_team_NUMBER: what team the bot is on
- participant_type_NUMBER: the type of the bot Accepted values are "human", "rlbot", "psyonix", "party_member_bot", and "controller_passthrough", You can have up to 4 local humans and they must be activated in game or it will crash.
If no player is specified you will be spawned in as spectator!
`human - not controlled by the framework`
`rlbot - controlled by the framework`
`psyonix - default bots (skill level can be changed with participant_bot_skill`
`party_member_bot - controlled by an rlbot but the game detects it as a human`
`controller_passthrough - controlled by a human but runs through the framework`
- participant_bot_skill_NUMBER: 0.0 is Rookie, 0.5 is pro, 1.0 is all-star
- participant_loadout_config_NUMBER: the path to the loadout.   This overrides the agent config if not None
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