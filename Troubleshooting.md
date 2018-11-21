# Common error messages

### This file does not have the right sections!

This usually means you used the wrong button in the GUI to load the .cfg file. For example, you will see this if you accidentally use the load button in the "overall config" section to try to load a bot config file.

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

This currently happens to people with strange letters in their steam name. We'll work on fixing this bug, but for now you can get around it by changing your steam name. Sorry!

# Problems that have no error message

### When running a .bat the console just opens for a quick second then goes away

There are a couple possible causes for this. We recommend taking these steps to get a proper error message:
1. Open a command prompt.
1. In the command prompt, navigate to the folder where the .bat file is located.
1. Run the .bat file by typing `.\run-gui.bat`, for example. Any errors will stay there for you to read.
