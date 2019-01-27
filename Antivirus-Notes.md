## Antivirus Notes
We have a few files which sometimes get caught by antivirus programs, and that tends to cause error messages when you try to run rlbot. Particularly the files [here](https://github.com/RLBot/RLBot/tree/master/src/main/python/rlbot/dll).

- Windows Defender is usually OK with these files.
- Some other antivirus programs will throw false positives.
- False positives are common for this type of software (we need to manipulate Rocket League in a way that looks spooky).
- Here's a [report](https://www.virustotal.com/#/file/c659c3c98f19e7c49db1767f548c773b08a72a1d8ca990557bc1d6883661aa6c/detection) to help reassure you.

Please don't disable your whole antivirus to get past this problem. You should be able to add specific exceptions for these files.

1. Look at the error message and take note of where the missing file is located.
1. Look in your antivirus software and see if the missing file or anything related has been "quarantined". Restore them.
1. Add an exception (a.k.a. exclusion) for your rlbot dll folder, or all the files in it. Example location: `C:\Users\tareh\AppData\Local\Programs\Python\Python36\lib\site-packages\rlbot\dll`
   - McAfee does it like this: https://www.youtube.com/watch?v=m9kKd2M0TQQ. You'll need to add the files in that folder one-by-one.
   - Windows Defender does it like this: https://support.microsoft.com/en-us/help/4028485/windows-10-add-an-exclusion-to-windows-security
     - **It may also be necessary to go to Virus and threat protection -> Threat history -> See full history -> Select the threat and choose 'Allow'**
   - For other antivirus programs, please search google to learn how to do it.
1. Get the files back.
   - If you are using the new GUI, you will need to uninstall and reinstall it.
   - If you are using the .bat files in RLBotPythonExample (or similar): In a command prompt, run `pip uninstall rlbot`. This will cause the .bat file to redownload everything the next time you run it, which should put everything back where it belongs.


### Examples of false positives

Windows Defender incorrectly identifying the injector as a trojan:

![](https://i.imgur.com/XiYaTqH.png)