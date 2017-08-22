Install python 3.x (tested in 3.5.2 and 3.5.3) 64 bit

Download this repository

Download pyvjoy, put the repo file in your Python/Lib/site-packages

[Download and install the latest version of VJoy ]
(https://sourceforge.net/projects/vjoystick/files/latest/download)

Copy "vJoyInterface.dll" from your vjoy install folder into the pyvjoy folder

Install x360ce, 32bit

Run "configreVjoy" and make sure 2 devices are green, if not, switch to tab 2 and add it as a new device

Run vJoyList if you want to check the previous step, 2 rows should be active and by running p2join (or any of the p2 button presses) you should see a row 2 turn red on the vJoyList

Run x360 as administrator from the rocketleague binary directory, make sure 2 controllers are active

Run Rocket League (window mode is useful if you want to switch to that)

Create an exhibition match

On the team select screen, run p2join.py (or p2start + p2 press a) and tab back into the game to get into split screen/have a car join in join the opposite team as yourself, but pause during the countdown to match start

Run runner.py and tab back into the game

Unpause
