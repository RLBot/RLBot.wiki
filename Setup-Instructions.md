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

## Download pyvjoy
https://github.com/tidzo/pyvjoy

You need to make pyvjoy accessible to RLBot. The best way is to copy pyvjoy to your Python/Lib/site-packages folder. If that doesn't work, try placing the pyvjoy folder in your Python/Lib folder instead (exact location varies by OS).

For example, you should end up with a file located at site-packages/pyvjoy/vjoydevice.py, among others.

## Install VJoy
https://sourceforge.net/projects/vjoystick/files/latest/download

Copy "vJoyInterface.dll" from your vjoy install folder into the pyvjoy folder. The 64 bit version works best for most people. If you guess wrong you'll later get an error message containing "ensure that vJoyInterface.dll is present", and you can try the other version instead.

## Install x360ce
http://www.x360ce.com/

The 32bit version works best for most people.  RocketLeague only plays as 32 bit so these have to be compatible. [(Direct Link)](https://github.com/x360ce/x360ce/blob/master/x360ce.Web/Files/x360ce.zip?raw=true)

## Configure VJoy

1. Run "configureVjoy" which should now be an installed program searchable in your start menu.
2. Make sure there there are two green tabs, if not, switch to tab 2 and click "Add Device".

To confirm that this worked, run vJoy Device List (which should also be searchable in your start menu), 2 rows should be active and by running `python p2PressStart.py` on the command line in your RLBot directory (or any of the p2 button presses) you should see a row 2 turn red on the vJoyList

## Set up x360ce

Before configuring x360ce, make sure Steam is not set to modify your controller input. This is the case when you have changed your circular deadzone into a square deadzone for example. If you did make modifications to your controller through Steam, make sure to disable this first. Otherwise, input sent with VJoy might not work in-game.

1. Copy the x360ce application to the Rocket League binary directory:

   **...\Steam\steamapps\common\rocketleague\Binaries\Win32**

   (Note that it is inside the **Win32** folder, with **RocketLeague.exe**)

2. Run x360 as administrator (make sure 2 controllers are active), this can be done with right clicking the application and 'Run as administrator'

# Running Bots

1. Run Rocket League (window mode is useful if you want to switch to that)
2. Inject DLL into rocket league [(Wiki Link)](https://github.com/drssoccer55/RLBot/wiki/Injecting-DLL-Instructions)
3. Run `python p2PressStart.py` in a command prompt, and quickly tab into the game. Player 2 should now be listed in-game.
4. Create an exhibition match.
5. Use the keyboard to join **blue** team (player 1 must be blue, or the bots will get the wrong inputs)
6. Run `python p2PressA.py`, and quickly tab into the game. Player 2 should press A, causing them to auto-join orange. The game will start, but you can hit Esc to pause it if you want.
7. Run `python runner.py` and tab back into the game

### Post-game

After a game ends, the bots will likely still be spamming joystick tilts, making it impossible to navigate the game menu. You can run `python resetDevices.py` to make them calm down.

If you start a new game, you should close and re-launch runner.py.

# Troubleshooting

## Bots are unexpectedly driving in circles
The most common cause is that the script which reads the game's memory starts getting the addresses wrong, and sending the bot bad input data. For example, it might mix up the ball location with the orange car location, and the AI will get very confused. You can eyeball the data coming out of the runner UI and probably see something wrong.

This happens every once in a while. Fix it by exiting runner.py, restarting the match in RL, and launching runner.py again.

## Rocket League doesn't recognize any controller input
It's possible you need to use a different Xinput dll with x360ce. Go to the `Game Settings` tab and in the right sidebar check all of the 32-bit boxes. That will add all versions of Xinput dll to the directory. Then save, restart rocket league, and try again.

![Checking all 32-Bit boxes](http://i.imgur.com/4fsybSz.png)

## USB controller doesn't function properly after installing x360ce
You might be missing controller vibration, or Rocket League might not pick up controller input after installing x360ce. Steps to solve it (note that this might only work for controllers that don't already rely on x360ce):

1. Move x360ce files from your Rocket League executable to somewhere else (or just delete them if you don't intend to use x360ce anymore).
2. Make sure your controller is plugged in.
3. Open Windows Device Manager.
4. Find your device, right click it and click "Uninstall device". [Image](http://i.imgur.com/02rc7o7.png)
5. Unplug your controller.
6. Replug your controller.
7. Update driver if necessary. [Image](http://i.imgur.com/E24dPfS.png)

## Known Error Messages

    File "c:\Users\Tyler\Code\RLBot\PlayHelper.py", line 67, in GetAddressVector
      addressList[40] = self.rwm.GetFinalAddress(processHandle, rocketLeagueBaseAddress, [0x0192F0A4, 0x688, 0x8, 0x30C]) # 
    Orange Boost address
    OverflowError: Python int too large to convert to C long

This happens consistently on certain stadiums. Try using Beckwith Park for now to avoid this.

    OSError: exception: access violation writing 0x00000002

This is one of the consequences of not following the instructions quite right, possibly mixing up 64 bit and 32 bit somewhere. Are you trying to use 32 bit python? Try 64 bit. See https://github.com/drssoccer55/RLBot/issues/2

    Unable to load vJoy SDK DLL.  Ensure that vJoyInterface.dll is present

Make sure you copied in the dll. If you did and you still get this, try switching to the other bit version. If you're using the one from the x64 folder, use the one from the x86 folder instead.

## Known Issues
The way values are obtained from memory is unreliable which leads to the overflow errors and incorrect values people have seen.  A fix is currently being worked on.