Bots have a function like `get_output(packet)` or something similar, depending on language. This gets called some number of times per second, I will refer to this as the tick rate.

There are several factors which influence tick rate:
1. The frame rate of Rocket League. If Rocket League is running at 60 FPS, the tick rate will get capped at 60, regardless of any other settings.
2. The PacketSendRate configuration in TARLBot.ini. This will also put a cap on your tick rate, regardless of any other settings. It is 60 by default. TARLBot.ini is typically located at `C:\Users\yourname\Documents\My Games\Rocket League\TAGame\Config\TARLBot.ini`.
3. The desired tick rate that you've configured for your bot. Most languages allow you to add an additional cap.
4. The tick rate can never be higher than 120, since this is the rate at which Rocket League simulates its physics.

This has the following implications:
* To run bots at a tick rate of 60 or under, the tick rate can be approximated by the following formula:  
`actualTickRate = min(rocketLeagueFPS, packetSendRate, desiredTickRate)`
* for a tick rate of 120, due to a bug in RL's hook for RLBOT, the actualTickRate can be approximated by the following graph:  
![](https://i.imgur.com/BFjihRD.png)  
To achieve a tick rate of 120, one option would be to cap Rocket Leagues FPS to exactly a multiple of 120. However since the FPS can still vary slightly, this will still result in a small amount of packets that are lost. A better approach is to set `packetSendRate` to *at least* twice the value of the desired tick rate.


## Specifying desired tick rate

### Python
In python, you can update your bot cfg file as seen in this example:
https://github.com/RLBot/RLBot/blob/652b8c3fd94b347fdc04daeb3e2c90702be30073/src/test/python/agents/atba/atba.cfg#L9

Python will assume your desired tick rate is 60 unless you override it. This is because TARLBot.ini is 60 by default, so the vast majority of bot makers have been developing and testing with 60.

### Java
In Java, you can configure your bot manager as seen in this example:
https://github.com/RLBot/RLBot/blob/652b8c3fd94b347fdc04daeb3e2c90702be30073/src/test/java/rlbot/JavaExample.java#L20

Java will assume your desired tick rate is 60 unless you override it. This is for the same reason as Python, and also because Java was hard-coded to use 60 for a long time.

### .NET / C#
In .NET, you can configure your bot manager as seen in this example:
https://github.com/RLBot/RLBot/blob/652b8c3fd94b347fdc04daeb3e2c90702be30073/src/test/cs/TestBot/Program.cs#L16

Here, 0 means that you wish to have your desired tick rate be unlimited. You may also pass numbers like 60 or 120.

## Speeding up the game

It can be useful to speed up the game for machine learning purposes. The RLBot framework is currently not well suited for this, as dropping ticks is unavoidable when speeding up beyond 3x-4x.

For this purpose, an alternative framework [SuperSonicML](https://github.com/GodGamer029/SuperSonicML) has been created by GodGamer029. It inserts the bot code directly into the game code using bakkesmod, speedups as much as 170x have been achieved. For information about how to achieve this speed up, feel free to ask in the discord.

It is also possible to run multiple instances of rocket league in parallel using steamless.

## Tips
- You should probably specify a tick rate that divides into 120. Tournaments generally run at 120Hz or 60Hz, and if you specify something weird like 100Hz, your bot will get called at varying intervals to achieve that average.
- In most languages, your choice of tick rate will not affect the 'freshness' of packets delivered. They should all be very fresh, about 1ms old, when they are delivered to you.
- If your bot is slow to compute a frame, you will fall behind and potentially miss a frame, since bots generally loop on a single thread. If you desire consistency, you may wish to configure a desiredTickRate that always gives enough time for your bot logic.
- To consistently give bots the same amount of execution time for every tick, rocket leagues fps should be locked to exactly the tick rate that you want the bots to run at. This is especially important if there are many bots running, for example in a tournament.
- It is possible to lock the FPS when RLBot is active, and unlock it when you're just playing normally. See the [RLBot Specific Game Settings](https://github.com/RLBot/RLBot/wiki/RLBot-Specific-Game-Settings#cap-the-in-game-fps-to-120-for-rlbot-uncap-the-fps-during-normal-play) page for instructions on how to do this.