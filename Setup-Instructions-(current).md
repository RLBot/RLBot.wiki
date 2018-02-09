# One Time Setup

## Guides

Here's a [video guide](https://www.youtube.com/watch?v=mPY1NxSAUZ0) that will get you started from scratch:

[![Tutorial Video](https://img.youtube.com/vi/mPY1NxSAUZ0/0.jpg)](https://www.youtube.com/watch?v=mPY1NxSAUZ0)


For a text guide, read below!

## Install Python

When installing, be sure to click the "Add Python to PATH" checkbox.

Versions known to work:
* 3.5.2 64 bit
* 3.5.3 64 bit
* 3.5.4 64 bit
* 3.6.2 32 bit
* 3.6.2 64 bit
* 3.6.4 64 bit [(Direct Link)](https://www.python.org/ftp/python/3.6.4/python-3.6.4-amd64.exe)

Versions known to NOT work:
* 3.4.3

When you're done, you should be able to open up a command prompt and enter `python --version` to verify that you installed it successfully. It will output something like `Python 3.6.4`.

## Download this repository
Use git clone.

# Running Bots
## Exhibition Match
1. Run Rocket League (window mode is useful if you want to switch to that)
2. Inject the DLL into rocket league by double-clicking RLBot_Injector.exe. For more info / troubleshooting, see the [wiki](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions).
4. Create an exhibition match with no bots and get to team selection screen
5. Specify configuration in rlbot.cfg for which bots and players you want to use.
6. Run runner.py and put Rocket League back in focus. Game should start automatically.
7. Press any key to terminate runner.py

## Training Mode
You can run your bot in training mode, e.g. free play, aerial training, custom training, etc.

1. Run Rocket League
1. Inject the DLL
1. Make sure your car is on blue mode (does it have the blue color scheme in the main menu?). If not, go to garage and choose "view blue car".
1. Start the training mode of your choice. Go ahead and spawn in.
1. Specify the following configuration in rlbot.cfg:
   - `num_participants = 1`
   - `participant_is_bot_0 = no`
   - `participant_is_rlbot_controlled_0 = yes`
1. Run runner.py. Your car should respawn as the bot and be under RLBot control.

I bet you're clever enough to do some of those steps out of order if you feel like it.


# Sample Config Files

These sample files are edited down to show the important parts for each configuration. Don't delete any lines in your config file.

## Human vs Bot
    [RLBot Configuration]
    num_participants = 2
    
    [Participant Configuration]
    participant_config_0 = atba.cfg
    participant_config_1 = your_bot.cfg
    
    participant_team_0 = 0
    participant_team_1 = 1
    
    participant_is_bot_0 = no
    participant_is_bot_1 = yes
    
    participant_is_rlbot_controlled_0 = no
    participant_is_rlbot_controlled_1 = yes
   