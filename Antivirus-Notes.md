## Antivirus Notes
We have a few files which sometimes get caught by antivirus programs, and that tends to cause error messages when you try to run rlbot. Particularly the files [here](https://github.com/RLBot/RLBot/tree/master/src/main/python/rlbot/dll).

- Windows Defender is usually OK with these files.
- Some other antivirus programs will throw false positives.
- False positives are common for this type of software (we need to manipulate Rocket League in a way that looks spooky).
- Here's a [report](https://www.virustotal.com/#/file/c659c3c98f19e7c49db1767f548c773b08a72a1d8ca990557bc1d6883661aa6c/detection) to help reassure you.

Please don't disable your whole antivirus to get past this problem. You should be able to add specific exceptions for these files.