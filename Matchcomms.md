## Matchcomms allows communication between participants in a match.

Use cases:
* Telling your teammate where you intend to go
* Setting parameters on bots in a training exercise
* Bootstrapping a more efficient form of communication

Currently only broadcasting to all participants is supported.

### Architecture
![matchcomms architecture](https://i.imgur.com/0fUc8Wg.png)

### Examples
[Python example for reading and replying to messages in a bot.](https://github.com/RLBot/RLBotTraining/blob/master/rlbottraining/example_bots/tweak_demonstration_bot/tweaked_bot.py)

[Example training exercise which sets parameters on the bot](https://github.com/RLBot/RLBotTraining/blob/master/tests/test_on_briefing_tweak.py)