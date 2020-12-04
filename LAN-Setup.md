### Setup 1 Requirements (Steam or Epic, online splitscreen)
- [Parsec](https://parsecgaming.com/)

### Instructions for Host

Only the host can loads bots into the game!
1. Start Rocket League with RLBotGUI (launch a match, then quit the match to the lobby).
1. Create a Parsec room and have your friends join
1. Start new match with bots and players
1. Have friends join appropriate team

### Instructions for Clients

1. Create a Parsec room and have your friends join
1. Press Start to join local lobby
1. Join appropriate team

----------------------------------------------------------------------------------

### Setup 2 Requirements  (Steam only, online private matches)
- [Hamachi](https://www.vpn.net/)
- [BakkesMod](http://www.bakkesmod.com/)
- [BakkesMod Rocket Plugin](https://bakkesplugins.com/plugins/view/26)
- [RLBotGUI](http://d2aly1rinbxnx9.cloudfront.net/RLBotGUI_1.0.exe) (only needed for the host)

Quick Note: If the host can forward port 7777 / configure their firewall, then neither the host nor the clients need to use Hamachi. Then the host only has to provide their ip to the clients who enter it into rocket plugin to connect. This allows more connections than the free version of Hamachi.

### Instructions for Host

Only the host can loads bots into the game!

1. Create a room in Hamachi and note the network id (tutorials can be found online).
1. Start Rocket League with RLBotGUI (launch a match, then quit the match to the lobby).
1. Use the Rocket Plugin to host a LAN match
   - Press the "home" key to open the Rocket Plugin menu.
   - Setting a large team size helps, otherwise bots may de-spawn after demos.
1. Tell your friends to join the match via Hamachi + Rocket Plugin (see below for details).
1. In RLBotGUI, set Extra -> Existing Match Behaviour -> Continue And Spawn.
1. Drag desired bots onto teams in RLBotGUI.
   - Don't worry about adding human players, the bots will just be added to the existing teams. Adding human players here may actually cause problems.
1. Click Start Match in RLBotGUI. Expect the bots to join the teams.


### Instructions for Clients

Use the standard procedure for joining a LAN match via Rocket Plugin. You can find more detailed tutorials elsewhere, here's a short summary:

1. Open Hamachi and join the host's network via the network id they tell you.
1. Right click on the host and click "Copy IPv4 Address".
1. Open Rocket League
1. Open the Rocket Plugin menu with the "home" key.
1. Paste the address into the "join" menu and click join.