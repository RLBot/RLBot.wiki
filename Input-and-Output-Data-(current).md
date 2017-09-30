The current input is a cstruct which looks like this.  I think this is a nice way to understand it but I will explain the values in English below as well.

	maxBoosts = 50
	maxCars = 10

	class Vector3(ctypes.Structure):
		 _fields_ = [("X", ctypes.c_float),
					("Y", ctypes.c_float),
					("Z", ctypes.c_float)]
					
	class Rotator(ctypes.Structure):
		 _fields_ = [("Pitch", ctypes.c_int),
					("Yaw", ctypes.c_int),
					("Roll", ctypes.c_int)]
					
	class ScoreInfo(ctypes.Structure):
		_fields_ = [("Score", ctypes.c_int),
					("Goals", ctypes.c_int),
					("OwnGoals", ctypes.c_int),
					("Assists", ctypes.c_int),
					("Saves", ctypes.c_int),
					("Shots", ctypes.c_int),
					("Demolitions", ctypes.c_int)]
					
	class PlayerInfo(ctypes.Structure):
		_fields_ = [("Location", Vector3),
					("Rotation", Rotator),
					("Velocity", Vector3),
					("AngularVelocity", Vector3),
					("Score", ScoreInfo),
					("bDemolished", ctypes.c_bool),
					("bSuperSonic", ctypes.c_bool),
					("bBot", ctypes.c_bool),
					("PlayerID", ctypes.c_int),
					("Team", ctypes.c_ubyte),
					("Boost", ctypes.c_int)]
					
	class BallInfo(ctypes.Structure):
		_fields_ = [("Location", Vector3),
					("Rotation", Rotator),
					("Velocity", Vector3),
					("AngularVelocity", Vector3),
					("Acceleration", Vector3)]
					
	class BoostInfo(ctypes.Structure):
		_fields_ = [("Location", Vector3),
					("bActive", ctypes.c_bool),
					("Timer", ctypes.c_int)]
					
	class GameInfo(ctypes.Structure):
		_fields_ = [("TimeSeconds", ctypes.c_float),
					("GameTimeRemaining", ctypes.c_float),
					("bOverTime", ctypes.c_bool)]

	class GameTickPacket(ctypes.Structure):
		_fields_ = [("gamecars", PlayerInfo * maxCars),
					("numCars", ctypes.c_int),
					("gameBoosts", BoostInfo * maxBoosts),
					("numBoosts", ctypes.c_int),
					("gameball", BallInfo),
					("gameInfo", GameInfo)]

        class SharedInputs(ctypes.Structure):
	        _fields_ = [("GameTickPacket", GameTickPacket)]