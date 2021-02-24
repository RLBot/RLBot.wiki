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

# TMCP 0.7

This is what a packet following TMCP looks like:

```python
{
  "tmcp_version": [0, 7],
  "team": int,
  "index": int,
  "action": {
    "type": string,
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

```python
{
  "type": "BALL",
  "time": float
}
```

+ `time` - Game time that your bot will arrive at the ball. Set to `-1` if this is unknown.

### "BOOST"

The bot is going for boost.

```python
{
  "type": "BOOST",
  "target": int
}
```

+ `target` - Index of the boost pad the bot is going to collect.

### "DEMO"

The bot is going to demolish another car.

```python
{
  "type": "DEMO",
  "time": float,
  "target": int
}
```

+ `time` - Game time that the bot will demo the other bot. `-1` for unknown.
+ `target` - Index of the bot that will be demoed.

### "WAIT"

The bot is waiting for a chance to go for the ball. Some examples are positioning (retreating/shadowing) and recovering.

```python
{
  "type": "WAIT",
  "ready": float
}
```

+ `ready` - A value of -1 signifies that the bot is NOT ready to go for the ball. Otherwise, the ready value indicates the projected intercept time in game time if the bot was to go for the ball.

### "DEFEND"

The bot is in a position to defend the goal and is not planning to move up. If the bot decides to leave net, signal this using either "BALL" (if going for a touch) or "WAIT" (if moving upfield).

A bot should use "DEFEND" to let its teammates know it is safe to move up a bit without worrying about an open net.

```python
{
  "type": "DEFEND"
}
```

# TMCP Implementations

## VirxERLU

If you use VirxERLU, your bot automatically sends out TMCP packets. To process incoming ones, add this to your bot in `main.py`:

```python
def handle_tmcp_packet(self, packet):
    super().handle_tmcp_packet(packet)
    # process the packet here
```

## TMCP Handler

Will made a [TMCP python package](https://pypi.org/project/tmcp/) with helper classes that handle everything protocol related.

To install, just do
```
pip install tmcp
```

Then you can use it like this:

```python
from tmcp import TMCPHandler, TMCPMessage, ActionType

class MyBot(BaseAgent):
    def initialize_agent(self):
        self.tmcp_handler = TMCPHandler(self)

    def get_output(self, packet: GameTickPacket) -> SimpleControllerState:
        # Receive and parse all new matchcomms messages into TMCPMessage objects.
        new_messages: List[TMCPMessage] = self.tmcp_handler.recv()
        # Handle TMCPMessages.
        for message in new_messages:
            if message.action_type == ActionType.BALL:
                print(message.time)
        
        ...

        # You can send messages like this.
        self.tmcp_handler.send_boost_action(pad_index)

        # Or you can create them and send them more directly:
        my_message = TMCPMessage.ball_action(self.team, self.index, estimated_time_of_arrival)
        self.tmcp_handler.send(my_message)
```

## Doing it yourself

Here is how you could do it without the handler:

```python
from queue import Empty
class MyBot(BaseAgent):
    def initialize_agent(self):
        self.ally_actions={}

    def receive_coms(self):
        for i in range(50):  # limit the amount of messages processed per tick.
            try:
                msg = self.matchcomms.incoming_broadcast.get_nowait() #grab a message from the queue
            except Empty:
                break

            if 'tmcp_version' not in msg or msg['team'] != self.team: #This message either isn't following the standard protocol or is intended for the other team. DO NOT spy on the other team for information
                continue

            #If we made it here we know it's information relevant to our team. Let's save it in a dictionary for reference later.
            self.ally_actions[msg['index']] = msg

    def send_coms(self):
        #for this example scenario let's assume that our bot is attacking the ball and aiming for prediction slice 100
        outgoing_msg = {
            'tmcp_version':[0,7],
            'team': self.team,
            'index': self.index,
            'action': {
                'type': "BALL",
                'time': self.get_ball_prediction_struct().slices[100].game_seconds #You'll likely have the ball predictions cached locally. This implementation is for demonstration purposes only
            }
        }
        self.matchcomms.outgoing_broadcast.put_nowait(outgoing_msg)    

    def get_output(self, packet: GameTickPacket):
        self.receive_coms() #get all the latest information from the network
        """
        all your packet processing logic goes here 
        """
        
        if plan != old_plan: #Ideally you only send out communications when your plans change. Sending 120 messages a second for example is just overkill and will eat into the processing time of your allies. Please take proper precautions to prevent excessive spam.
            self.send_coms()

        return self.controls
```