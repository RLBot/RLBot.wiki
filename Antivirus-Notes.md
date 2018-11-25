## Antivirus Notes
We have a few files which sometimes get caught by antivirus programs, and that tends to cause error messages when you try to run rlbot. Particularly the files [here](https://github.com/RLBot/RLBot/tree/master/src/main/python/rlbot/dll).

- Windows Defender is usually OK with these files.
- Some other antivirus programs will throw false positives.
- False positives are common for this type of software (we need to manipulate Rocket League in a way that looks spooky).
- Here's a [report](https://www.virustotal.com/#/file/c659c3c98f19e7c49db1767f548c773b08a72a1d8ca990557bc1d6883661aa6c/detection) to help reassure you.

Please don't disable your whole antivirus to get past this problem. You should be able to add specific exceptions for these files.

1. Look at the error message and take note of where the missing file is located.
2. Search on google for the way to add an exception in the antivirus software you have.
3. Add an exception for the whole folder (probably the `rlbot/dll` folder). Example location: `C:\Users\tareh\AppData\Local\Programs\Python\Python36\lib\site-packages\rlbot\dll`
4. In a command prompt, run `pip uninstall rlbot`. This will cause the .bat file to redownload everything the next time you run it, which should put everything back where it belongs.