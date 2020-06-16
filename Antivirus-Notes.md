## Antivirus Notes
If the RLBotGUI.exe file opens then immediately closes, view instructions [here](#fix-2)

We have a few files which sometimes get caught by antivirus programs, and that tends to cause error messages when you try to run RLBot. Particularly the files [here](https://github.com/RLBot/RLBot/tree/master/src/main/python/rlbot/dll).

- Windows Defender is usually OK with these files.
- Some other antivirus programs will throw false positives.
- False positives are common for this type of software (we need to manipulate Rocket League in a way that looks spooky).
- Here's a [report](https://www.virustotal.com/gui/file/6c6e5fb57e9e080d75ac9f4e39f3ccc07bd701ce00378c28bab93d54dfcc50fa/detection) to help reassure you.

![](https://i.imgur.com/zB0JuBp.png)

### Please don't disable your whole antivirus to get past this problem. You should be able to add specific exceptions for these files.

#### Fix #1

1. Look at the error message and take note of where the missing file is located.
2. Look in your antivirus software and see if the missing file or anything related has been "quarantined". Restore them.
3. Add an exception (a.k.a. exclusion) for your RLBot dll folder, or all the files in it. Example location: `C:\Users\USERNAME\AppData\Local\RLBotGUIX\Python\Lib\site-packages\rlbot\dll`
   - McAfee does it like this: [youtube.com/watch?v=m9kKd2M0TQQ](https://www.youtube.com/watch?v=m9kKd2M0TQQ). You'll need to add the files in that folder one-by-one.
   - Windows Defender does it like this: [...microsoft.com/en-us/help/4028485/windows-10-add-an-exclusion...](https://support.microsoft.com/en-us/help/4028485/windows-10-add-an-exclusion-to-windows-security)
     - **It may also be necessary to go to Virus and threat protection -> Threat history -> See full history -> Select the threat and choose 'Allow'**
   - For other antivirus programs, please search google to learn how to do it.
4. Get the files back.
   - If you are using the new GUI, you will need to uninstall and reinstall it.
   - If you are using the .bat files in RLBotPythonExample (or similar): In a command prompt, run `pip uninstall rlbot`. This will cause the .bat file to redownload everything the next time you run it, which should put everything back where it belongs.

#### Fix #2

You might also be having a problem with your firewall. Windows Defender Firewall has been known to wrongly block RLBotGUI.exe in the past. To fix this problem:

1. Go to Control Panel
2. System and Security
3. Under Windows Defender Firewall, click "Allow an app through Windows Firewall"
4. Click "Change settings" (In the top-left-ish)
5. Click "Allow another app" (In the bottom-left-ish)
6. Navigate to RLBotGUI.exe and select it. (The name of the file is "Created by BAT2EXE.net". I don't know why, but it is.)
7. Click "Network types..."
8. Make sure that both Private and Public networks are checked
9. Click "OK"
10. Click "Add"
11. Click "OK"

You're done!