# **The Physics Of Jumping**

There are several forces that can be acting on a Rocket League car at any moment and understanding their influence is an important step to give your bot the most accurate and dependable utilities. This section will be focused on the mechanics of jumping and how these forces interact to allow you to accurately simulate a jump and provide useful information such as how high your bot can reach and at what time they'll get there. So let's get started by first declaring these "_forces_" I've been referring to thus far.

**Gravity:** Under normal circumstances gravity functions much like you'd expect. It constantly applies a force downwards towards the floor. By default the force is 650 uu/s^2 but that's not a given. Luckily the current gravity value is supplied within the GameTickPacket (GameTickPacket.game_info.world_gravity_z) passed to your bot's get_output() every frame.

**Sticky Force:** This force is responsible for the magnet like effect pulling your wheels to walls and other surfaces. This force unlike gravity is applied in the relative down direction pushing the car's wheels towards a surface in the immediate vicinity with the force of 325 uu/s^2. This effect only persists for a short time after jumping thankfully and is no longer a consideration after 3 frames in the air after a jump. This results in a force of 8.125 ((1/120)*3*325) being negated from jumps. 

**Jump Impulse:** the instantaneous force applied in the relative up direction (towards your car's ceiling) of 292 when the jump button is first pressed. This force is the same for the first jump as well second jump without a flip.

**Jump Hold Bonus:** This is the upwards velocity bonus granted for holding down the jump button on the first jump. It can grant a total additional 1458 force in the relative upwards direction over 0.2s. Holding jump longer than 0.2s grants no additional bonus. A minimum of 3 ticks of jump bonus is applied to the first jump resulting in an additional 36.45 ((1/120)*3*1458) force over the first 3 frames of a jump.

**Throttle Acceleration:** Believe it or not, throttle still has an effect on your car even while airborne. Forward throttle while airborne exerts a force of 66.667 uu/s^2 in your car's relative forward direction. Reverse throttle's effect is halved with a force of 33.334 uu/s^2 in the relative backwards direction.

### Implementing A jump Simulation
The following code snippet provides a naïve implementation of a jump simulation .
`
def naive_jump_simulation()->float:
`

### Useful Considerations For Implementing Jumping Simulations And Mechanics
* The second jump remains viable for 1.25s after first jump is released or 0.2s after it was first pressed, whichever is soonest
* The maximum speed of a car in Rocket League is 2300. Any forces applied that would result in a magnitude exceeding 2300 will be applied as per usual but then normalized back down to the limit of 2300.

Note: Rocket League's physics engine runs at 120hz so all calculations provided are based on that number as the base of a time step (1/120). 