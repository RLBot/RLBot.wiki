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

== Player Information ==

{|
| Value || Value Description
|-
| X || axis that is parallel with midfield line.  When facing orange goal, left is +x and and right is -x.  Middle is 0.  Walls are about +/-4080
|-
| Y || axis that goes through the goals.  +x is towards orange goal.  -x is towards blue goal.  Midfield is 0.  Walls are +/- 5940
|-
| Z || up/down axis
|-
| Yaw || 16384 facing orange goal, -16384 facing blue goal, if facing orange goal, 0 is left and 32768 is right.
|}

== Player Information ==

{|
| Index || Name || Value Description
|-
| input[0][0] || Blue Boost || Amount of boost blue has [0-100]
|-
| input[0][1] || Blue Z || Z is about -120 back of blue goal, -100 blue goal line, 0 for midfield, 100 orange goal line, 120 back orange goal. Blue Z is the Z position of the blue car.
|-
| input[0][2] || Ball Z || (See Blue Z)
|-
| input[0][3] || Orange Z || (See Blue Z)
|-
| input[0][4] || Blue Y || About 0 for ground, about 40 for ceiling.
|-
| input[0][5] || Blue X || -82 for right wall when facing orange goal, 82 for left wall facing orange goal. 0 is middle of goal.
|-
| input[0][6] || Ball Y || (See Blue Y)
|-
| input[0][7] || Ball X || (See Blue X)
|-
| input[0][8] || Blue Rot1 || 1 when front of car pointing towards positive x, 0 when front of car facing z direction, -1 when facing -x direction. Angles in between filled in.
|-
| input[0][9] || Blue Rot2 || Same as Rot4 but when upside down 1 and -1 switched.
|-
| input[0][10] || Blue Rot3 || Bottom of wheels facing ground/ceiling = 0. Wheels facing -x = 1, wheels facing +x = -1
|-
| input[0][11] || Blue Rot4 || 1 when front of car facing positive z, -1 when facing negative z, 0 when facing + or - x.
|-
| input[0][12] || Blue Rot5 || Same as Rot1 except when upside down 1 and -1 switched.
|-
| input[0][13] || Blue Rot6 || Wheels facing -z = 1, wheels facing +z = -1, wheels on ground / ceiling = 0
|-
| input[0][14] || Blue Rot7 || Car nose facing up = 1, car nose facing down = -1, car on ground/ceiling = 0
|-
| input[0][15] || Blue Rot8 || Wheels +x and nose +z = -1, wheels +x and nose -z = 1, wheels -x and nose +z = 1, wheels -x and nose -z = -1
|-
| input[0][16] || Blue Rot9 || Wheels on ground = 1, wheels facing ceiling = -1, wheels on wall = 0
|-
| input[0][17] || Orange Y || (See Blue Y)
|-
| input[0][18] || Orange X || (See Blue X)
|-
| input[0][19] || Orange Rot1 || (See Rotation values above)
|-
| input[0][20] || Orange Rot2 || 
|-
| input[0][21] || Orange Rot3 || 
|-
| input[0][22] || Orange Rot4 || 
|-
| input[0][23] || Orange Rot5 || 
|-
| input[0][24] || Orange Rot6 || 
|-
| input[0][25] || Orange Rot7 || 
|-
| input[0][26] || Orange Rot8 || 
|-
| input[0][27] || Orange Rot9 || 
|-
| input[0][28] || Blue X Velocity || 
|-
| input[0][29] || Blue Y Velocity || 
|-
| input[0][30] || Blue Z Velocity || 
|-
| input[0][31] || Ball X Velocity || 
|-
| input[0][32] || Ball Y Velocity || 
|-
| input[0][33] || Ball Z Velocity || 
|-
| input[0][34] || Orange X Vel || 
|-
| input[0][35] || Orange Y Vel || 
|-
| input[0][36] || Orange Z Vel || 
|-
| input[0][37] || Orange Boost || Amount of boost orange has [0-100]
|}