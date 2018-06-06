== Values From Game ==
The current input is a cstruct which looks like this. Each bot will receive one instance of the GameTickPacket class.

    MAX_BOOSTS = 50
    
    
    class Vector3(ctypes.Structure):
        _fields_ = [("x", ctypes.c_float),
                    ("y", ctypes.c_float),
                    ("z", ctypes.c_float)]
    
    
    class Rotator(ctypes.Structure):
        _fields_ = [("pitch", ctypes.c_int),
                    ("yaw", ctypes.c_int),
                    ("roll", ctypes.c_int)]
    
    
    class Physics(ctypes.Structure):
        _fields_ = [("location", Vector3),
                    ("rotation", Rotator),
                    ("velocity", Vector3),
                    ("angular_velocity", Vector3)]
    
    
    class Touch(ctypes.Structure):
        _fields_ = [("player_name", ctypes.c_wchar * MAX_NAME_LENGTH),
                    ("time_seconds", ctypes.c_float),
                    ("hit_location", Vector3),
                    ("hit_normal", Vector3)]
    
    
    class ScoreInfo(ctypes.Structure):
        _fields_ = [("score", ctypes.c_int),
                    ("goals", ctypes.c_int),
                    ("own_goals", ctypes.c_int),
                    ("assists", ctypes.c_int),
                    ("saves", ctypes.c_int),
                    ("shots", ctypes.c_int),
                    ("demolitions", ctypes.c_int)]
    
    
    class PlayerInfo(ctypes.Structure):
        _fields_ = [
                    ("physics", Physics),
                    ("score_info", ScoreInfo),
                    ("is_demolished", ctypes.c_bool),
                    # True if your wheels are on the ground, the wall, or the ceiling. False if you're midair or turtling.
                    ("has_wheel_contact", ctypes.c_bool),
                    ("is_super_sonic", ctypes.c_bool),
                    ("is_bot", ctypes.c_bool),
                    # True if the player has jumped. Falling off the ceiling / driving off the goal post does not count.
                    ("jumped", ctypes.c_bool),
                    # True if player has double jumped. False does not mean you have a jump remaining, because the
                    # aerial timer can run out, and that doesn't affect this flag.
                    ("double_jumped", ctypes.c_bool),
                    ("name", ctypes.c_wchar * MAX_NAME_LENGTH),
                    ("team", ctypes.c_ubyte),
                    ("boost", ctypes.c_int)]
    
    
    class BallInfo(ctypes.Structure):
        _fields_ = [("physics", Physics),
                    ("latest_touch", Touch)]
    
    
    class BoostPadState(ctypes.Structure):
        _fields_ = [("is_active", ctypes.c_bool),
                    ("timer", ctypes.c_int)]
    
    
    class GameInfo(ctypes.Structure):
        _fields_ = [("seconds_elapsed", ctypes.c_float),
                    ("game_time_remaining", ctypes.c_float),
                    ("is_overtime", ctypes.c_bool),
                    ("is_unlimited_time", ctypes.c_bool),
                    # True when cars are allowed to move, and during the pause menu. False during replays.
                    ("is_round_active", ctypes.c_bool),
                    # Only false during a kickoff, when the car is allowed to move, and the ball has not been hit,
                    # and the game clock has not started yet. If both players sit still, game clock will eventually
                    # start and this will become true.
                    ("is_kickoff_pause", ctypes.c_bool),
                    # Turns true after final replay, the moment the 'winner' screen appears. Remains true during next match
                    # countdown. Turns false again the moment the 'choose team' screen appears.
                    ("is_match_ended", ctypes.c_bool)]

    class GameTickPacket(ctypes.Structure):
        _fields_ = [("game_cars", PlayerInfo * MAX_PLAYERS),
                    ("num_cars", ctypes.c_int),
                    ("game_boosts", BoostPadState * MAX_BOOSTS),
                    ("num_boost", ctypes.c_int),
                    ("game_ball", BallInfo),
                    ("game_info", GameInfo)]
    
