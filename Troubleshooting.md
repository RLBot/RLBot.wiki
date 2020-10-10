# Problems that have no error message

*Normally* there's an error message that you can search for in this wiki. In rare cases things will just crash, you can find solutions in this section.

### Fails to start match, no error in console

Try hitting 'enter' in the console, sometimes that gets it unstuck.

### After install, RLBot doesn't open (gets stuck updating/collecting packages)

This usually happens because of:
1. slow internet (try giving it 5 minutes)
2. pip (python's package installer) broke

If you've given it time and nothing's happened:
1. Restart your computer and try again
2. If that doesn't work, delete pip's cache (located in Appdata -> Local -> pip) and try again


### Rocket League crashes

Maybe it crashed right away, or maybe after you tried to start a match. Sometimes `std exception` will appear in the console, but that's just a side effect of the game crashing.

Normally this is caused by either Alpha Console or BakkesMod. Try disabling both of those and try again.

If that doesn't help, the next step in diagnosis is to look in the file at `My Documents\My Games\Rocket League\TAGame\Logs\Launch.log`. Avoid uploading it in public because it may include your real name, but you could DM it to a moderator. Normally at the end of the file there's a clue about why the game crashed.

### When running a .bat the console just opens for a quick second then goes away

There are a couple possible causes for this. We recommend taking these steps to get a proper error message:
1. Open a command prompt.
1. In the command prompt, navigate to the folder where the .bat file is located.
1. Run the .bat file by typing `.\run-gui.bat`, for example. Any errors will stay there for you to read.

### Nothing happens when hitting the Run button in the GUI

If there's really no error or any extra output after you hit the run button: Certain antivirus programs, like McAfee, Norton, etc can cause this. Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.

### Frame stuttering when using RLBot
#### Plan A
First off, try restarting your computer or closing background applications. 
#### Plan B
Close or disable DropBox if you happen to be running it.

#### Plan C
If this doesn't work, you may need to start Rocket League in RLBot mode manually. To do this, simply:
1. Open steam
2. Right click on Rocket League in the steam library
3. Select properties
4. Click "Set Launch Properties"
5. Type "-rlbot" into the box
6. Launch Rocket League
7. After Rocket League has started, launch RLBot and start a match.

Note that after doing this you will need to reset your launch properties (Navigate to "Set Launch Properties" and remove the "-rlbot" text) in order to play Rocket League online.

### Python Acting Super Weird
Sometimes on Windows 10, `~\AppData\Local\Microsoft\WindowsApps` will end up on your system path, which supplies a fake python.exe taking you to the Microsoft Store. This causes bizarre things to happen, e.g. nothing at all being printed when you run `python --version`. 

You can confirm whether this is happening to you by opening a command prompt and running `where.exe` like this:

```
>where.exe python
C:\Users\tareh\AppData\Local\Microsoft\WindowsApps\python.exe
```

If it shows the Microsoft\WindowsApps\python.exe one at the top, you need to fix it. You can try this:

https://superuser.com/questions/1437590/typing-python-on-windows-10-version-1903-command-prompt-opens-microsoft-stor

# Common error messages

### Encountered a std exception: listen
RLBot needs to open a port to work properly. If it can't find one, you'll get stuck at the menu screen when you try to start a match, and you'll see `Encountered a std exception: listen` in the console. Sometimes rebooting can fix this. If it doesn't, there may be some other program that interferes with the port, or windows might be preventing you from using that port. We're still trying to find the best advice for this situation.

### Encountered a std exception:

Sometimes accompanied by BufferOverfilledError. Most common cause of this is having BakkesMod running at the same time as RLBot. In most cases this is fine, but it seems like certain BM plugins might cause issues, we don't know which.

### FileNotFoundError [WinError 2]: The system cannot find the file specified
This is usually an antivirus issue, especially if this error is preceded by `subprocess.Popen([os.path.join(get_dll_directory(), "RLBot.exe")])`. Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.

### This file does not have the right sections!

This usually means you used the wrong button in the GUI to load the .cfg file. For example, you will see this if you accidentally use the "Load" button in the "overall config" section to try to load a bot config file. [Use this "Load" button to load in bot .cfg files.](https://cdn.discordapp.com/attachments/348659150793736193/513514017147322368/unknown.png)

### 'python' is not recognized as an internal or external command

When installing python, did you remember to use the "Add Python to PATH" checkbox? If not, you can uninstall and reinstall python using that option.

### Please check that the file exists and your antivirus is not removing it

Certain antivirus programs, like McAfee, Norton, etc like to either remove or lock our important files. Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.

### Windows: OSError: [WinError 1450] Insufficient system resources exist to complete the requested service

Probably another antivirus problem.
Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.
Additionally you might need to run as a Windows administrator

### Encountered exception:  [WinError 5] Access is denied

Probably another antivirus problem. Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.

### OSError: [WinError 225] Operation did not complete successfully because the file contains a virus or potentially unwanted software

Please see https://github.com/RLBot/RLBot/wiki/Antivirus-Notes for help dealing with this.

### java.lang.UnsatisfiedLinkError: A dynamic link library (DLL) initialization routine failed.

You may need to run your .bat files as administrator to get past this error.

### Could not locate a suitable bot class in module

This means that your bot's python file was found, but there's something messed up in it. Did you remember to save your files? Did you accidentally change the part where your bot class extends one of our framework classes?

### ModuleNotFoundError: No module named 'rlbot'

This means the initial installation failed for some reason. You will need to look at other parts of the error message to see the real problem. Possible causes:
 - Having spaces or unusual letters in your folder path can cause problems. Try uninstalling python and reinstall with the choice "install for all users" which will generally install to a more reliable path.
- If you also the the error `No matching distribution found for PyQt5` then it you might be using an old version of Python, or you might be using Anaconda. Please install Python 3.6 and try with that.

### ModuleNotFoundError: No module named 'numpy'

This numpy is a special requirement for certain bots, and you need to install it manually.
1. Open a windows command prompt
2. Run `pip install numpy`

### java.lang.RuntimeException: java.nio.charset.MalformedInputException: Input length = 1

It will probably also include `at rlbot.flat.PlayerInfo.name(PlayerInfo.java:37)`. If so:

This currently happens to people with strange letters in their Steam name. We'll work on fixing this bug, but for now you can get around it by changing your Steam name. Sorry!

### Could not find a version that satisfies the requirement PyQt5

Your system might be using python 2 instead of python 3. This can happen even if you successfully installed python 3 and added it to your path. Verify whether this is the case by running `python --version`. If it says python 2, try these:

1. Make sure you've installed python 3 and chosen "Add to PATH" during the installation.
1. Open the windows "environment variables" dialog and make sure that python 3 is listed *before* python 2.

### Scratch: The project file that was selected failed to load.

We're using Scratch 3.0 which is pre-release and a bit buggy. Sometimes the save gets corrupted. Here's how to avoid that, and recover your file if it does get corrupted:

- If you save a vector in a variable then save your project, it will be broken.
- If you somehow insert null values into a list then save your project, it will be broken.

General strategy for recovering the file:

1. Hit F12 in your browser to view the javascript console and read the error that appears when you try to upload the broken file. It will look something like this:
```
gui {"validationError":"Could not parse as a valid SB2 or SB3 project.","sb2Errors":[{"keyword":"required","dataPath":"","schemaPath":"#/required","params":{"missingProperty":"objName"},"message":"should have required property 'objName'"}],"sb3Errors":[{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf/0/type","params":{"type":"string"},"message":"should be string"},{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf/1/type","params":{"type":"number"},"message":"should be number"},{"keyword":"oneOf","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/definitions/stringOrNumber/oneOf","params":{"passingSchemas":null},"message":"should match exactly one schema in oneOf"},{"keyword":"type","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/oneOf/1/type","params":{"type":"boolean"},"message":"should be boolean"},{"keyword":"oneOf","dataPath":".targets[0].lists['g*`|xWn5EppiH.9NKPVF'][1][0]","schemaPath":"#/oneOf","params":{"passingSchemas":null},"message":"should match exactly one schema in oneOf"}]}
```
2. Your sb3 is really a zip file, so unzip it and look inside project.json. 
3. Search for xWn5EppiH.9NKPVF and see if there's anything funky saved in it, and manually make a fix. For a list, you could delete the list items. For a variable, you could set it to "". 
4. Then put the fixed version of project.json back in the zip and try uploading again.

### Microsoft .NET Framework Unhandled Exception

> System.ComponentModel.Win32Exception (0x80004005): Only part of a ReadProcessMemory or WriteProcessMemory request was completed

![](https://i.imgur.com/BwrSdmS.png)

This usually happens when Rocket League hasn't been opened yet but RLBot has started already. Launch Rocket League and run RLBot after Rocket League has started.

If the above solution doesn't work, you may need to install the redistributables. Most people already have these redistributables, but you might be missing them:
- https://go.microsoft.com/fwlink/?LinkId=746572
- https://go.microsoft.com/fwlink/?LinkId=746571

### Cannot proceed because VCRUNTIME140.dll was not found

Try downloading these (fix not confirmed):
- https://go.microsoft.com/fwlink/?LinkId=746572
- https://go.microsoft.com/fwlink/?LinkId=746571

### Application Error: The application was unable to start correctly (0xc000007b).
- Restart your computer

### Import errors:
If you run into an import error that works fine when testing outside of rlbot but crashes when loading your agent, it can most often be solved by simply moving the import statement to your agent's init method. This is helpful for libraries such as tensorflow and rlutilities

### Cannot not import 'lib' from 'numpy'
This means that numpy failed to install correctly. To fix it: 
1. Find the folder where RLBotGUI's Python is installed. The location probably appeared in the console, it will be something like `C:\Users\<you>\AppData\Local\RLBotGUI\Python\`
2. Open a command prompt in that location. You can do it like this: https://gyazo.com/bf7f945fcec8dc10d042d98f1040689a
   - Make sure the command prompt opens in the right folder location. To check, you can run the command `dir` and you should see python.exe somewhere in the list.
3. Run the command `python.exe -m pip install numpy`. If it works, you'll see output like this:
![Running install command](https://media.discordapp.net/attachments/348659150793736193/609127258468122634/unknown.png)

Now try using RLBotGUI again.


