We're moving to version 1.0, and you'll need to make some very small changes to your bot so you don't get left behind. Once you're on 1.0, you'll get to enjoy [ball path prediction](https://github.com/RLBot/RLBot/wiki/Ball-Path-Prediction) and [game state manipulation](https://github.com/RLBot/RLBot/wiki/Manipulating-Game-State)!

If you are comfortable with git and you're tracking one of the RLBot*Example repositories, just `git pull`. Otherwise, keep reading.

## Python
Make a requirements.txt file and update your bat files just like this: https://github.com/RLBot/RLBotPythonExample/commit/3be9666789936c9ef986127409b099016e5461ca

## Java
Make a change to your requirements.txt and your build.gradle file just like this:
https://github.com/RLBot/RLBotJavaExample/compare/9a8a54b73abd863cab49d2bf9c32252bccc16923...b4cc85c869a48cbd07ca4dd55e067105f5e9755a

Then, if you're using IntelliJ, use the plugin to refresh the gradle project.

## C#
Make a requirements.txt file and update your bat files just like this:
https://github.com/RLBot/RLBotCSharpExample/commit/0b2223338ffcec744748c0e2b7d70ae76bd66f7d

Also, go to "Manage NuGet Packages" and upgrade your rlbot dependency.