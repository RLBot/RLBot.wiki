Hello everyone! We're proud to announce that the Psyonix bot API has finally been integrated into RLBot! We hope you're just as excited as we are about this milestone! 🎉

## Fancy Video
https://www.youtube.com/watch?v=NAIBFm7_8to

## Details

We have rolled out a pre-release version of the new RLBot to get feedback before we release fully. Scroll down to the "pre-release notes" section for instructions on trying it out! TL;DR: `pip install rlbot==1.15.0a1`

Check out this diagram to get some intuition for this migration. Everything on the left staying the same or as close to the same as possible, so your bots are expected to keep working with no changes required!

![](https://i.imgur.com/bB8ZXKv.png)

## What you can expect from this new version of RLBot
We're aiming for a backwards compatibility with this first bot API release, so expect your bots to play almost exactly like they used to!
- The renderer now has occlusion, so 3D lines disappear behind objects correctly!
- You can still use state setting, except:
  - Can’t manipulate boost pads
  - Can’t mess with the car’s jump state
  - Can’t provide partial location / velocity, must fully specify
- The GameTickPacket will have all the same data except:
  - It will have non-interpolated values straight from the physics engine, same as RigidBodyTick!
  - Latest ball touch will always be blank for now
- Unfortunately, quick chat is not supported yet
- We only support Soccer, exhibition mode at the moment.
- The game data will currently update in memory at 60Hz, ~~regardless of Rocket League's frame rate~~ (anecdotally it seems to be capped at the frame rate). We may be able to tune that later.
- The Psyonix API itself and the code that interfaces with it directly are closed source at the moment.

## What you can look forward to in the future
- No more breaking after updates! Since RLBot no longer relies on DLL injection, RLBot will continue to work after every Rocket League update.
- LAN support is a possibility in the future. With a virtual LAN (VLAN), this could mean being able to play against bots on different machines over the internet, with your friends!
- Support for Linux and macOS is planned!
- Rumble support is planned. Bots will be able to take part in the mayhem!
- Unrelated to the API:
  - DomNomNom is working on a team communication system for bots.
  - Chip is working on advanced pathfinding for bots.

## Pre-release notes
We still need time to iron out some bugs and we need your help! If you're brave enough to try the pre-release version, update RLBot using `pip install rlbot==1.15.0a1` or change to `1.15.0a1` in your requirements.txt. This works with the latest version Rocket League, when launching RLBot from command line, old GUI, or Cleopetra. New GUI is a bit trickier and you might want to wait until we're out of alpha for that.

Test out your bots and report any bugs to #issues-and-bugs or the GitHub repository's Issues page: https://github.com/RLBot/RLBot/issues. We appreciate all the help we can get!

We don't expect to be in pre-release for too long, but please be patient while everything is sorted out and bugs are squashed!

List of Busted Bots
- Self-Driving Car, probably because we’re not supporting RigidBodyTick at the moment.
- NV Derevo, don’t know why
- KipjeBot, don’t know why

Thank you to everyone for sticking with the community! Of course, a massive thank you to Psyonix for supporting us and giving us the API! We can't wait to see RLBot evolve further!