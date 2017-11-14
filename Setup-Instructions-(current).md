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
1. Run Rocket League (window mode is useful if you want to switch to that)
2. Inject DLL into rocket league [(Wiki Link)](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions)
4. Create an exhibition match with no bots and get to team selection screen
5. Specify configuration in rlbot.cfg for which bots and players you want to use.
6. Run runner.py and put Rocket League back in focus. Game should start automatically.
7. Press any key to terminate runner.py


# Troubleshooting

    OSError: exception: access violation writing 0x00000002

Are you trying to use 32 bit python? Try 64 bit.
