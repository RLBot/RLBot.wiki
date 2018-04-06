
***

# RLBot is currently broken due to the new tournaments update, please hold on while we fix it!

***

# One Time Setup

Here's a [video guide](https://www.youtube.com/watch?v=Xn8amOA0cMA) that will get you started from scratch:

[![Tutorial Video](https://img.youtube.com/vi/Xn8amOA0cMA/0.jpg)](https://www.youtube.com/watch?v=Xn8amOA0cMA)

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
1. Run Rocket League (window mode is useful if you want to switch to that)
2. Inject the DLL into rocket league by double-clicking RLBot_Injector.exe. For more info / troubleshooting, see the [wiki](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions).
3. Execute `python runner.py`. Game should start automatically. **You did it!**

When you're done, press any key to terminate `runner.py`

## Changing which bots are used
There's a file called [`rlbot.cfg`](https://github.com/RLBot/RLBot/blob/master/rlbot.cfg) which controls what bots (or humans) are on what team. Change it and save it before executing `python runner.py`.

Read the comments in each section to understand how it works. One thing to note is that RLBot can always possess a player, regardless of whether the game considers it to be a human or a bot.

## Changing the arena and mutators

You can customize your games if you load up an exhibition match before running runner.py.

1. Run Rocket League
2. Inject the DLL
3. In the Rocket League menu, go to Play -> Play Local -> Exhibition
4. Choose the arena and mutators you want
5. Create match
6. Execute `python runner.py`.

# Other Game Modes

## Training Mode
You can run your bot in training mode, e.g. free play, aerial training, custom training, etc.

1. Make sure your car is on blue mode (does it have the blue color scheme in the main menu?). If not, go to garage and choose "view blue car".
1. Start the training mode of your choice. Go ahead and spawn in.
1. Specify the following configuration in rlbot.cfg:
   - `num_participants = 1`
   - `participant_is_bot_0 = no`
   - `participant_is_rlbot_controlled_0 = yes`
1. Run runner.py. Your car should respawn and be under RLBot control.

## Human vs Bots

Humans should have the following configuration in rlbot.cfg:
   - `participant_config_0 = ./agents/atba/atba.cfg`  (doesn't matter except for appearance)
   - `participant_is_bot_0 = no`
   - `participant_is_rlbot_controlled_0 = no`

(substitute different numbers instead of _0 as necessary)

# Other Programming Languages
## Java

See the instructions here: https://github.com/RLBot/RLBot/tree/master/agents/java_demo

Plus a [video guide](https://www.youtube.com/watch?v=3ezF6gMpfn8) to take you through it:

[![Java Tutorial](https://img.youtube.com/vi/3ezF6gMpfn8/0.jpg)](https://www.youtube.com/watch?v=3ezF6gMpfn8)