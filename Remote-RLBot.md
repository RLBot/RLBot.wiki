There are some situations where it's nice to have bot logic running on a different computer than Rocket League. For example, you could be in a classroom setting where one computer runs Rocket League, and multiple students are programming bots with low powered / unsupported laptops. This system makes it possible.

This is currently NOT recommended for use outside of a LAN environment, since no latency compensation has been attempted.

## Alpha Mode
This feature is currently in alpha. If you want to try it now:
- Use the old style RLBot setup where you install python / use the bat files
- Run `pip uninstall rlbot` 
- Run `pip install --index-url https://test.pypi.org/simple/ rlbot`

## Setup

The rlbot.cfg file (found in the example bot repositories) now supports `networking_role` and `network_address` settings.

### Client Computers

```
[RLBot Configuration]
networking_role = remote_rlbot_client
network_address = 127.0.0.1

[Match Configuration]
existing_match_behavior = Continue And Spawn
```

Replace 127.0.0.1 with the address given by the person hosting Rocket League. The `Continue And Spawn` setting will allow multiple people to connect to the same match, rather than causing it to restart.

### Host Computer
```
[RLBot Configuration]
networking_role = remote_rlbot_server
```
In addition to the above config, make sure your firewall allows inbound TCP connections on port 34990.

## Architecture
![](https://i.imgur.com/0d6Elff.png)

[Edit Diagram](https://sequencediagram.org/index.html#initialData=C4S2BsFMAICVILYHtg1gGQEIoFA4A4CGATqAMYhEB2wA5sUgK77QBUrAypMQG7fsES5SoRr0mLAMQBRaQDE5stq1hIyAa0jBo6SIVqNIAoqRAVq21Rq069ByDkhUAJnhPCL45tBnyAggrKGNjAAHSQAB5GrIKm5qKWWCjhUdAAFAAWSADOwACUji6FrrEeCV4s7ADC4CBOwMZCZiJiDN6+cgFyQUlhkdGlzRZwvSkwaWS19QVOru5D5W1StbQZwACekODgSADuyiHQAAoMZJDZ2Y1xLdoAkjTcAGaEZ9AAIujog-E00IcAsqJ9Nxvjc-igdEhaGZirCcFQUDAkHxiCMQmN0llcnkAFy5ITQWq5JwgKi0aBIKjQAAqVSOOGCyX66UmdRoeQAtAA+Rl9VKZHL5HFkSlUSBkYAAGmg2SIuypACMIWlaUcCryMQLsdyrJptLp9IYcTK5Yrlar1aNmVr8jqrfzWdMcaSwCBCOBoI9GNtoM5CMBCDKqIR8NkstoVXSCgjUBSUWimfysULiJBocTUY6aAy1HrbIbIHb0dbk7jSWRUwh6u7ff7A8w-bHI2qGfbxqWi4nxlmheXK9WPY36-hG+MLbF3VBwPDEXHuAm+d2puznVQRcR8EhiP6YKSZQHUDPY8j5xqS4Ky2ut5vt7G9-jDyZJ1sKY9HjgAUDaNxufdUMRnleD50Bxb9tCHHA-yeF4YGAztFxZZchUeLQyAyaARQQfAoFjId0jDEhIGcaAq2QYh1gKKCAJg95Pm5T9g2-YgcVTYBGGIKkIIY4FiHoiF0ChMxVx4JBNGgMCAH0mGAfBGGAD9+MEsg+O0QFGO4YVKWABhwGyBTVK-H8uSowDYM+PFZgwrSdL0kyaLgnk20QtkhScABHQxDCsmgbPwjJCOI0itwoo8kXjM8HSQ3FoFTQhiI8yBDFbYtIpczlHJS9sLwslxvO0pBdPSccIqy7UeVzGwDXsHLiJFHyCuyIqoyAA)