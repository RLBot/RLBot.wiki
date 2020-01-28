Sometimes it can be useful to have access to game values while not being a bot playing within the match. The code below is some python boilerplate code to get you started implementing your own creations.


```python
import time

from rlbot.setup_manager import SetupManager
from rlbot.utils.structures.game_interface import GameInterface
from rlbot.utils.structures.game_data_struct import GameTickPacket
from rlbot.utils.logging_utils import get_logger


class Observer():
    def __init__(self):
        self.manager = SetupManager()
        self.manager.connect_to_game()
        self.game_interface = GameInterface(get_logger("observer"))
        self.game_interface.load_interface()
        self.game_interface.wait_until_loaded()
        self.main()

    def main(self):
        while True:
            packet = GameTickPacket()
            self.game_interface.update_live_data_packet(packet)
            gametime = "{:.2f}".format(packet.game_info.seconds_elapsed)
            print(f"{gametime} seconds have elapsed.")
            time.sleep(0.1)


if __name__ == "__main__":
    obv = Observer()
```


If you run the above code, it will remain idle until a match is launched and it can connect to a game. Then it will be given packet information the same as if it were an active bot and thus begin spouting out the game time every 1/10th of a second. This in itself may not be very practical but it shows you how to gain access to the gameTickPacket and extract useful information from it while not being an active participant in a match.