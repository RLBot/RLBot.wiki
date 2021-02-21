# TMCP is in BETA

Expect frequent changes to the protocol while it is still being developed.

## About

*TMCP* stands for the *Team Match Communication Protocol*. It is attempt at standardising inter-bot communication.

Currently, the match communication system, or match comms, is only supported by Python bots. See [RLBot/wiki/Matchcomms](https://github.com/RLBot/RLBot/wiki/Matchcomms) for more information on how to use it.

Match comms do not allow for team-only messages. Until this is implemented, TMCP operates on an honour system: a bot should not look at packets from bots on another team.

## Sending packets

Bots should avoid spamming packets.
They should aim for a maximum of 10 packets per second.

**Only send a packet when something has changed.**
If you want to refine a time estimate sent in a previous message, only do so if the time difference is > 0.1 seconds.

## Receiving packets

Packets will only be received when something has changed. If you haven't received a packet from another bot, assume that nothing as changed.

***

# TMCP 0.5

This is what a packet following TMCP looks like:

```
{
  'tmcp_version': [0, 5],
  'team': int,
  'index': int,
  'action': {
    'type': string,
    ...
  }
}
```

- `tmcp_version`
  - Major: 0 for beta, and 1 for not beta.
  - Minor: Revision number

- `team` - The team of the bot that sent the packet. 0 for blue and 1 for orange. This will be removed once match comms allows for team-only communication.

- `index` - The index of the bot that sent the packet. If you are using the hivemind, make this the index of the bot which is carrying out the action.

- `action` - The current action that the bot is taking. This is an object. The types can be seen below.


### "BALL"

The bot is going for the ball.

```
{
  'type': "BALL",
  'time': float
}
```

+ `time` - Game time that your bot will arrive at the ball. Set to `-1` if this is unknown.

### "BOOST"

The bot is going for boost.

```
{
  'type': "BOOST",
  'target': int
}
```

+ `target` - Index of the boost pad the bot is going to collect.

### "DEMO"

The bot is going to demolish another car.

```
{
  'type': "DEMO",
  'time': float,
  'target': int
}
```

+ `time` - Game time that the bot will demo the other bot. `-1` for unknown.
+ `target` - Index of the bot that will be demoed.

### "WAIT"

The bot is waiting for a chance to go for the ball or boost. Some examples are positioning (retreating/shadowing) and recovering.

```
{
  'type': "WAIT"
}
```