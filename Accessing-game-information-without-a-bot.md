Sometimes it can be useful to have access to game values, debug rendering or state setting while not being a bot playing within the match. The code below is some python boilerplate code to get you started implementing your own creations.


```python
import time

from rlbot.setup_manager import SetupManager
from rlbot.utils.structures.game_data_struct import GameTickPacket
from rlbot.utils.game_state_util import GameState


class Observer():
    def __init__(self):
        self.manager = SetupManager()
        self.manager.connect_to_game()
        self.game_interface = self.manager.game_interface
        self.main()

    def main(self):
        # state setting
        self.game_interface.set_game_state(GameState(console_commands=["Stat FPS"]))
        while True:
            # updating packet
            packet = GameTickPacket()
            self.game_interface.update_live_data_packet(packet)
            # rendering
            color = self.game_interface.renderer.white()
            text = f"seconds_elapsed : {packet.game_info.seconds_elapsed}"
            self.game_interface.renderer.begin_rendering()
            self.game_interface.renderer.draw_string_2d(20, 200, 2, 2, text, color)
            self.game_interface.renderer.end_rendering()
            time.sleep(0.1)


if __name__ == "__main__":
    obv = Observer()
```


If you run the above code, it will remain idle until a match is launched and it can connect to a game. Then it will be given packet information the same as if it were an active bot and thus begin rendering the game time every 1/10th of a second. This in itself may not be very practical but it shows you how to gain access to the gameTickPacket, debug rendering and even state setting while not being an active participant in a match.