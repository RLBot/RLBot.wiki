## Common error messages

### This file does not have the right sections!

This usually means you used the wrong button in the GUI to load the .cfg file. For example, you will see this if you accidentally use the load button in the "overall config" section to try to load a bot config file.

### java.lang.UnsatisfiedLinkError: A dynamic link library (DLL) initialization routine failed.

You may need to run your .bat files as administrator to get past this error.

### Could not locate a suitable bot class in module

This means that your bot's python file was found, but there's something messed up in it. Did you remember to save your files? Did you accidentally change the part where your bot class extends one of our framework classes?

### ModuleNotFoundError: No module named 'rlbot'

This means the initial installation failed for some reason. You will need to look at other parts of the error message to see the real problem. Possible causes:
 - Having spaces or unusual letters in your folder path can cause problems. Try uninstalling python and reinstall with the choice "install for all users" which will generally install to a more reliable path.

## Problems that have no error message

### When running a .bat the console just opens for a quick second then goes away

There are a couple possible causes for this. We recommend taking these steps to get a proper error message:
1. Open a command prompt.
1. In the command prompt, navigate to the folder where the .bat file is located.
1. Run the .bat file by typing `.\run-gui.bat`, for example. Any errors will stay there for you to read.