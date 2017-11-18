# One Time Setup
## Install Python
Versions known to work:
* 3.5.2 64 bit
* 3.5.3 64 bit
* 3.5.4 64 bit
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

# Troubleshooting

    OSError: exception: access violation writing 0x00000002

Python 32 bit support has been added so update your local repository to the latest version.  If you still have issues try using 64 bit python.
