# TMCP is currently a BETA concept!

This is meant as a guide for implementing this in your own bot, and is semi-frequently updated!

## About

Currently, the match communication system is only supported by Python bots. See [RLBot/wiki/Matchcomms](https://github.com/RLBot/RLBot/wiki/Matchcomms) for more information on how to use the match communication system.

From now on, the match communication system will be referred to as "match comms" or "mcs".

Currently, while in beta, TMCP operates on an honor system. Your bot shouldn't look at packets from bots from the other team. This is temporary, a proper team-only match comms system will be implemented into RLBot.

## Sending packets

Please aim for your bot to send packets at a maximum of 10hz (0.1 seconds). ONLY SEND A PACKET WHEN SOMETHING HAS CHANGED. For TIME, a CHANGE > 0.1 SECONDS warrants a new packet being sent.

## Receiving packets

Packets will only be received when something has changed. If you haven't received a packet from another bot, assume that nothing as changed.

## TMCP 0.3

```
{
  'tmcp_version': 0.3,
  'team': int,
  'index': int,
  'action': {
    'type': string,
    ...
  }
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

The current action that the bot is taking. This is an object. Current options are:


#### "BALL"

The bot is going for the ball.

```
{
  'type': "BALL",
  'time': float
}
```

+ `time` - Game time that your bot will arrive at the ball. Set to `-1` if this is unknown.

#### "BOOST"

The bot is going for boost.

```
{
  'type': "BOOST",
  'target': int
}
```

+ `target` - Index of the boost pad the bot is going to collect.

#### "DEMO"

The bot is going to demolish another car.

```
{
  'type': "DEMO",
  'time': float,
  'target': int
}
```

+ `time` - Game time that the bot will demo the other bot. `-1` for unknown.
+ `target` - Index of the bot that will be demo'd.

#### "WAIT"

The bot is waiting for a chance to go for the ball or boost. Some examples are positioning (retreating/shadowing) and recovering.

```
{
  'type': "WAIT",
  'time': float
}
```

+ `time` - Estimated game time that this action will be completed. `-1` for unknown or inapplicable.