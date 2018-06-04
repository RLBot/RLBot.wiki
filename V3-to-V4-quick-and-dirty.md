This is assuming you have forked/cloned/downloaded https://github.com/RLBot/RLBot/
And now want to be on v4

This is the messy guide if you do not like messy solutions this is not the guide for you

## Option 1: New repo
Clone/Fork/Download https://github.com/RLBot/RLBotPythonExample
Now copy the bot code that you have made yourself and replace the agent code in this example.
Follow the instructions in that repo

## Option 2: Old repo
Delete all files in your folder EXCEPT the bot code that you have made yourself
Download https://github.com/RLBot/RLBotPythonExample and move the code from this into your existing repo
Follow the instructions in https://github.com/RLBot/RLBotPythonExample for setup


# BOTH
Make your agent extend the base agent
You need to import this
`from rlbot.agents.base_agent import BaseAgent`

And then you need this in after your class

`class YOUR_CLASS_HERE(BaseAgent):`

rename `get_output_vector` to `get_output`

and inside it

call this:
`game_tick_packet = self.convert_packet_to_v3(game_tick_packet)`

This gives us the legacy packet.  We want everyone to move to the newest version of the packet but this will allow you to get started.

Note that this does cost some performance to do the conversion.

Finally We no longer accept an array but instead a SimpleControllerState
you can use this until you convert over:

`return self.convert_output_to_v4(PREVIOUS OUTPUT ARRAY)`