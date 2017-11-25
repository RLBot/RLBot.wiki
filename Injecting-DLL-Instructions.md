These are the instructions for using Cheat Engine.  Cheat Engine is good because it doesn't trip any anti-virus software for me.  If you don't want to use cheat engine, check out the pinned "RLBot_Injector.exe" in the faq channel of the discord.  This could trigger your anti-virus software because dll injection is a tool used by viruses.  It is a false positive though and safe to use.  You can also find other software to do dll injection online.

# CCMan's RLBot_Injector.exe
This executable is now in the repository! It can trip some anti-virus programs but it works fine with windows defender on Windows 10.  Here is the virustotal: [https://www.virustotal.com/#/file/c659c3c98f19e7c49db1767f548c773b08a72a1d8ca990557bc1d6883661aa6c/detection](https://www.virustotal.com/#/file/c659c3c98f19e7c49db1767f548c773b08a72a1d8ca990557bc1d6883661aa6c/detection)

Just place exe in same folder as the dll and either double click or run from command line. You should also run it from the same directory that the dll is in to get it to work. The executable will have an audio clip of "Activated" and close itself on success.

# CheatEngine Method
[Download CheatEngine](http://www.cheatengine.org/downloads.php)

## Injecting DLL
1. Run CheatEngine (I have been able to use both 32 and 64 bit)
2. Click the computer with the magnifying glass:

![](https://i.imgur.com/MiWFDm9.png)

3. Select Rocket League and "Open":

![](https://i.imgur.com/KhAXZEq.png)

4. Click "Add Address Manually":

![](https://i.imgur.com/dBJUQGl.png)

5. Press "Ok". I don't care if you type anything here:

![](https://i.imgur.com/GzDietr.png)

6. Right click the address you added and select "Browse this memory region" or highlight the address with a single left click and press ctrl+b

![](https://i.imgur.com/pYD4gBA.png)

7. In the memory viewer select Tools -> Inject DLL

![](https://i.imgur.com/DlnRzFm.png)

8. Select the RLBot.dll from this directory press open.  Might need to agree to a couple more dialogs as well.



