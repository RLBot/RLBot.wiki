# This specification is in ALPHA! Expect breaking changes, and the only person you could complain to is me tarehart, and I will chuckle softly

Sockets are currently available with Windows support only. Linux coming soon.

You can use https://github.com/RLBot/RLBot/tree/master/src/main/cpp/RLBotInterface/src as a reference implementation in c++.

## Connecting
Prerequisites (handled automatically by RLBotGUI / the RLBot framework):
- Rocket League must be running under the `-rlbot` flag.
- RLBot.exe must be running. After it successfully connects to Rocket League, it will start listening on TCP port 23234.

As a client, connect to TCP port 23234. **Note: please expect to receive the port as a parameter in the future rather than hard coding**

## Incoming Data

Once you're connected, you will start receiving data in this format:
- First two bytes are an integer (big-endian) which specifies the data type (see list below).
- Next two bytes are an integer (big endian) which specifies the number of bytes in the payload.
- Remaining bytes are the payload. The logic for parsing it will depend on the data type, but generally it will be binary data in [flatbuffer format](https://google.github.io/flatbuffers/). Using tools provided by Google (i.e. flatc.exe) and [rlbot.fbs](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs) you can auto-generate code in various languages suitable for parsing the payload data.

### Data types
Types expected to flow from RLBot to the client are in bold. Some are bi-directional.

1. **[Game tick packet](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L201-L208)** (arrives at a high rate according to https://github.com/RLBot/RLBot/wiki/Tick-Rate except "desired tick rate" is not relevant here)
2. **[Field info](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L256-L259)** (sent once when a match starts, or when you first connect)
3. **[Match settings](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L784-L796)** (sent once when a match starts, or when you first connect)
4. [Player input](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L33-L36)
5. Actor mapping data (deprecated, related to https://github.com/RLBot/RLBot/wiki/Remote-RLBot)
6. Computer id (deprecated, related to https://github.com/RLBot/RLBot/wiki/Remote-RLBot)
7. [Desired game state](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L323-L329)
8. [Render group](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L367-L371)
9. **[Quick chat](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L462-L474)**
10. **[Ball prediction](https://github.com/RLBot/RLBot/blob/5b1f3310993d75a33ea96c3516de0a0f2c4eb47b/src/main/flatbuffers/rlbot.fbs#L510-L515)** (sent every time the ball diverges from the previous prediction, or when the previous prediction no longer gives a full 6 seconds into the future).

## Sending Data

Send data to the same TCP socket, using the same format (two bytes for type, two bytes for size). You can send match settings (starts a new match), player input, desired game state, render group, and quick chat.

Consult https://google.github.io/flatbuffers/ to learn how to construct the byte array for your payload in the language of your choice.

## Future plans
- Allow clients to send a message specifying what incoming data types they're interested in, e.g. they can opt out of ball predictions or whatever else.
- Allow clients to connect on a different port and exchange data in json format instead of flatbuffers.