Requirements:
- Host:
  - RLBot
  - Any VPN for VLANs (e.g. Hamachi)
- Client:
  - Same VPN as host
  - A program which sets up Direct IP (e.g. Rocket Launcher)

This example will be using Hamachi and Rocket Launcher.

---

### The host
The host will need to create a room in Hamachi, and allow others to join (tutorials can be found online)

The host will also need to set up RLBot and RLBotGUI. RLBotGUI has a switch that sets the mode of the game to support LAN, enable this BEFORE running a match. To launch an RLBot LAN match, make sure to start a LAN match first, and AFTER the match has loaded, click run. Players can only join AFTER the bots have loaded in.

> Note: Do NOT add human players to the GUI, this will potentially crash the game.

&nbsp;

### Clients
The clients will need to right-click the Host (after joining the network) and click "Copy IPv4 Address". This copies the IP of the host to clipboard.

Clients need to set up Direct IP; To do so, run Rocket Launcher as administrator, then go to the Direct IP tab. Rocket Launcher requires WinPCap, so download and install it with the provided button.
Once installed, simply enter the IP you copied previously, and press Run.

---

After that you should be all set! Feel free to run any bot you'd like with your friends, and report back any bugs you find with this method!
