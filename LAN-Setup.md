Requirements:
- Host:
  - RLBot
  - Any VPN for VLANs (e.g. Hamachi)
- Client:
  - Same VPN as host
  - A program which sets up Direct IP (e.g. Rocket Launcher, [available here](https://drive.google.com/file/d/1w7-z4JcdVOk97Ry1W8E6i8J7H56sjSVg/view?usp=sharing))
    - Alternatively, the new Bakkesmod plugin [Rocket Plugin](https://bakkesplugins.com/plugins/view/26) can do the same thing.

This example will be using Hamachi and Rocket Launcher.

---

### The host
The host will need to create a room in Hamachi, and allow others to join (tutorials can be found online)

The host will also need to set up RLBot and RLBotGUI. 
1. Start Rocket League with RLBot (launch a match & quit the match to the lobby).
2. Start a LAN match manually in the Rocket League in-game menu.
3. In RLBotGUI, you will need to set Extra -> Continue And Spawn.
4. Set up whatever bots you want in RLBotGUI.
5. Click Start Match in RLBot GUI.
6. Human players can only join AFTER the bots have loaded in.


> Note: Do NOT add human players to the GUI, this will potentially crash the game.

&nbsp;

### Clients
The clients will need to right-click the Host (after joining the network) and click "Copy IPv4 Address". This copies the IP of the host to clipboard.

Clients need to set up Direct IP; To do so, run Rocket Launcher as administrator, then go to the Direct IP tab. Rocket Launcher requires WinPCap, so download and install it with the provided button.
Once installed, simply enter the IP you copied previously, and press Run.

---

After that you should be all set! Feel free to run any bot you'd like with your friends, and report back any bugs you find with this method!
