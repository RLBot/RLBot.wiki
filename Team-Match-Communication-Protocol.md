# TMCP is currently a BETA concept!

This is meant as a guide for implementing this in your own bot.
It is also under VERY ACTIVE development, currently getting updated every few minutes.

## About

Currently, the match communication system is only supported by Python bots. See [RLBot/wiki/Matchcomms](https://github.com/RLBot/RLBot/wiki/Matchcomms) for more information on how to use the match communication system.

From now on, the match communication system will be referred to as "match comms" or "mcs".

Currently, while in beta, TMCP operates on an honor system. Your bot shouldn't look at packets from bots from the other team. This is temporary, a proper team-only match comms system will be implemented into RL.

## Sending packets

Please aim for your bot to send packets at a maximum of 10hz (0.1 seconds). ONLY SEND A PACKET WHEN SOMETHING HAS CHANGED. For TIME, a CHANGE > 0.1 SECONDS warrants a new packet being sent.

## TMCP 0.2

```
{
  'tmcp_version': 0.2,
  'team': int,
  'index': int,
  'action': string,
  'action_target': int,
  'action_time': float
}
```

### tmcp_version

#### Major

0 for beta, and 1 for not beta.

#### Minor

Revision number

### team

The team of the bot that sent the packet. 0 for blue and 1 for orange. This will exist until the TMCP gets rid of the honors system. 

### index

The index of the bot that sent the packet.

### action

The current action that the bot is taking. This is a string. Current options are:

+ `"BALL"`
+ `"BOOST"`
+ `"DEMO"`
+ `"WAIT"`

#### "BALL"

The bot is going for the ball.

#### "BOOST"

The bot is going for boost.

#### "DEMO"

The bot is going to demolish another car.

#### "WAIT"

The bot is waiting for a chance to go for the ball or boost. Some examples are positioning (retreating/shadowing) and recovering.

### action_target

This is an integer, and it shouldn't be used if the action is "BALL" or "WAIT".

#### "BOOST"

This should be the index of the boost that's going to be collected.

#### "DEMO"

This should be the index of the car that's going to demo'd.

### action_time

The estimated time that said action is completed. This is NOT relative; it should be the game time that it will be completed, even if it's only an estimation. This could be the time that the bot is going to arrive at the ball/boost. Send `-1` if you don't know when the action will be completed, or if it isn't applicable.