# One Time Setup
## Install Python
Versions known to work:
* 3.5.2 64 bit
* 3.5.3 64 bit
* 3.5.4 64 bit
* 3.6.2 32 bit
* 3.6.2 64 bit [(Direct Link)](https://www.python.org/ftp/python/3.6.2/python-3.6.2-amd64.exe)

Versions known to NOT work:
* 3.4.3

## Download this repository
Use git clone.

# Running Bots
## Exhibition Match
1. Run Rocket League (window mode is useful if you want to switch to that)
2. Inject DLL into rocket league [(Wiki Link)](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions)
4. Create an exhibition match with no bots and get to team selection screen
5. Specify configuration in rlbot.cfg for which bots and players you want to use.
6. Run runner.py and put Rocket League back in focus. Game should start automatically.
7. Press any key to terminate runner.py

## Training Mode
You can run your bot in training mode, e.g. free play, aerial training, custom training, etc.

1. Run Rocket League
1. Inject DLL into rocket league [(Wiki Link)](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions)
1. Make sure your car is on blue mode (does it have the blue color scheme in the main menu?). If not, go to garage and choose "view blue car".
1. Start the training mode of your choice. Go ahead and spawn in.
1. Specify the following configuration in rlbot.cfg:
   - `num_participants = 1`
   - `participant_is_bot_0 = no`
   - `participant_is_rlbot_controlled_0 = yes`
1. Run runner.py. Your car should respawn as the bot and be under RLBot control.

I bet you're clever enough to do some of those steps out of order if you feel like it.


# Sample Config Files

## Human vs Bot
    [RLBot Configuration]
    # Number of bots/players which will be spawned.  We support up to max 10.
    num_participants = 2
    
    [Participant Configuration]
    # Put the name of your bot config file here.  Only total_num_participants config files will be read!
    # Everything needs a config, even players and default bots.  We still set loadouts and names from config!
    participant_config_0 = atba.cfg
    participant_config_1 = your_bot.cfg
    
    # team 0 shoots on positive goal, team 1 shoots on negative goal
    participant_team_0 = 0
    participant_team_1 = 1
    
    # Accepted values are "1", "yes", "true", and "on", for True, and "0", "no", "false", and "off", for False
    # You can have up to 4 local players and they must be activated in game or it will crash.
    # If no player is specified you will be spawned in as spectator!
    participant_is_bot_0 = no
    participant_is_bot_1 = yes
    
    # Accepted values are "1", "yes", "true", and "on", for True, and "0", "no", "false", and "off", for False
    # By specifying 'no' here you can use default bots like the rookie, all-star, etc.
    participant_is_rlbot_controlled_0 = no
    participant_is_rlbot_controlled_1 = yes
   