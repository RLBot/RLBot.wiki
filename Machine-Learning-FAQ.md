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

A: It would be quite the project to clone Rocket League, but there is no reason that would not work with a little elbow grease! @Roboserg#9216 is also already working on it with quite good progress, an open source WIP version coming soon (tm). Here's a sneak peak: https://twitter.com/RobosergTV/status/1242117123406581760?s=20

***

Q: Can I use Reinforcement Learning to make a bot?

A: The game can't be run headless or sped up beyond a certain point, so the necessary training time is unattainable at the moment.

***

Q: Can't I use a tiered reward function for Reinforcement Learning to speed it up?

A: It took OpenAI Five 45,000 years of DoTA 2 time to learn. There is not much that can be done in RL without speeding up the game.

***

Q: Can't we just speed up the game?

A: Speeding up the game will not make any dent in the amount of data needed to learn.

More in Depth:
Deep Mind and Open AI Final test was close to 200 years per a day of game play and took around 2 months.
So Assuming we do everything perfectly on the first run:
We get 100x speedup by going headless
We get 100 simultaneous contributors
it will take 1 year to reach pro
Math:
`(200 * 365 * 24) / 24 / 100 / 100 * 2` = 14 months
A little over 1 year.

Some more to this.
Rocket league runs at its lowest at 30 frames per a second.
This would mean that to get a 100x speedup you would need your model to run at 3000 calls per a second.  Most consumer GPUs can not run machine learning models that fast.

100 simultaneous contributors was used by getting the peak average value from a similar project Leela Chess.
For some stats the community dedicated to just this single engine is the same size as the community dedicated to all of RLBot

***

Q: Why do people normalize the inputs to a Neural network?

A:
Consider the case where each element of the input vector is drawn from a different distribution.

1. Because all the parameters of our model will be initialized with mean 0, the classification boundaries of every node in the model must intersect 0. If the correct classification boundaries for some number of the distributions represented in the input data do not intersect 0, our model must adjust the classification boundaries for some number of nodes to intersect whatever the means of those distributions are before the classification boundaries of any nodes can begin to be oriented around the data-set. To avoid this, we can normalize all the input data to have mean 0 so that in many cases our model will only need to orient its classifiers during training.

2. There may be inputs which lie on intervals that far exceed the interval of other inputs (e.g. an input on the interval [-10^3, 10^3] and another input on the interval [-1, 1]). If this happens, the relative contribution of the larger input to the back-propagated gradient will completely overwhelm the contribution of the input on the smaller interval. To avoid this, we can scale all our inputs to be on a common interval such that they all contribute equally to the gradient.

In both of the above cases, the suggested normalization techniques may not be necessary. In some cases normalizing the input data may be harmful to the training process, but in many cases doing one or both of the above suggestions will be helpful.