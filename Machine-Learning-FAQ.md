Q: I'm new to ML, where should I start?

A: There are a lot of helpful resources pinned to the ml-discussion channel of the [RLBot discord](https://discord.gg/S2Y2Kdr).

***

Q: What can I use ML for in Rocket League?

A: Lots of things! Optimizing mechanics (wave-dashing, aerials, power-sliding, etc), analyzing replays (predicting shot percentages, car positions, etc), and much more. The sky is the limit if you put your mind to it!

***

Q: Can something be done with the replays available at [calculated.gg](https://calculated.gg/)?

A: Player inputs aren't available in replays but can be estimated via tools like [carball](https://github.com/SaltieRL/carball). Tools like [Training Data Extractor](https://github.com/oxrock/TrainingDataExtractor) can be used to reformat replay data into something similar to a game tick packets used in rlbot. 

***

Q: Can player inputs be inferred between frames in replays?

A: Maybe! There have been attempts, but no one has managed to do it yet. You could be the first!

***

Q: Can we get pros to send us replays and train a bot off of those?

A: The number of replays required for that to be useful would be in the tens of thousands. It is unlikely that a bot could be trained directly from them, but there are many interesting things you could do with high level replays!

***

Q: Can I make a clone of Rocket League for training and then transfer it to the real game?

A: It would be quite the project to clone Rocket League, but there is no reason that would not work with a little elbow grease!

***

Q: Can I use Reinforcement Learning to make a bot?

A: The game can't be run headless or sped up beyond a certain point, so the necessary training time is unattainable at the moment.

***

Q: Can't I use a tiered reward function for Reinforcement Learning to speed it up?

A: It took OpenAI Five 45,000 years of DoTA 2 time to learn. There is not much that can be done in RL without speeding up the game.

