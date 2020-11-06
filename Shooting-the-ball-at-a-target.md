## This tutorial is NOT language-specific!

Get ready for an onslaught of vector math!

### Targets

Firstly, we need our targets. This will be a list of two vectors. The first vector will be the left-most target, and the second will be the right-most target.

[Useful game values](https://github.com/RLBot/RLBot/wiki/Useful-Game-Values)

For example, our left-most target vector could be `[800, 5213, 228.5]` (orange's left goal post) and our right-most target vector could be `[-800, 5123, 228.5]` (orange's right goal post). These values have been adjusted to account for the ball's radius (which is 92.75).

### Direction of approach

Now we need to find the direction that we need to hit the ball in. It wouldn't be fun if we ended up hitting the ball away from the goal!

In order to do this, we need the following information:
* Left-most target
* Right-most target
* Ball location
* Car location

Let's get started!

```c
Vector car_to_ball_direction = normalize(ball_location - car_location)

Vector ball_to_left_target_direction = normalize(left_target_location - ball_location)
Vector ball_to_right_target_direction = normalize(right_target_location - ball_location)
```

These are a bunch of directions, and they're fairly well described just by the variable names. You will have to implement your own normalize function, but [here the math behind it if you didn't know](http://www.fundza.com/vectors/normalize/). *Many example bots, including the ones for Python and Java, already have vector classes that have implemented this for you!*

Next, we need some way to change `car_to_ball_direction` so that it's between `ball_to_left_target_direction` and `ball_to_right_target_direction`. That's what the following function `clamp2D` does.

```c
Vector clamp2D(Vector direction, Vector left_most_direction, Vector right_most_direction) {
    bool is_right = dotProduct(direction, crossProduct(right_most_direction, [0, 0, -1])) < 0
    bool is_left = dotProduct(direction, crossProduct(left_most_direction, [0, 0, -1])) > 0

    if ((dotProduct(right_most_direction, crossProduct(left_most_direction, [0, 0, -1])) > 0) ? (is_right && is_left) : (is_right || is_left))
        return direction

    if (dotProduct(left_most_direction, direction) < dotProduct(right_most_direction, direction))
        return right_most_direction

    return left_most_direction
}
```

You will also have to implement your own dotProduct and crossProduct functions. [See here to learn how to find the dot product of two vectors](https://www.mathsisfun.com/algebra/vectors-dot-product.html) and [see here to learn how to find the cross product of two vectors](https://www.mathsisfun.com/algebra/vectors-cross-product.html). *Many example bots, including the ones for Python and Java, already have vector classes that have implemented this for you!*

* Similar to integer clamping, clamp2D forces a direction between `left_most_direction` and `right_most_direction`.
* Such that `left_most_direction` < `direction` < `left_most_direction` in terms of clockwise rotation.
* Note that this is only in the x-axis and y-axis - clamping the z-axis isn't necessary for this problem.

Now we can use the `clamp2D` function.

```c
Vector direction_of_approach = clamp2D(direction, ball_to_left_target_direction, ball_to_right_target_direction)
```

This is the direction that our bot should approach the ball at.

### Ball location offset

Next, we're going to take the ball's radius as well as our direction of approach into account in order to offset our final target from the ball's location.

The basis behind this is that we will go in the opposite direction of our direction of approach, and give the direction a magnitude of 92.75 (which is the ball's radius).

```c
Vector offset_ball_location = ball_location - (direction_of_approach * 92.75)
```

### Aligning with the direction of approach

This is where the math gets into approximations. What we need to do is cause the car the slowly circle around `offset_ball_location` until our direction to the ball matches or is close to `direction_of_approach` while also getting closer and closer to the target.

```c
Vector side_of_vector = sign(dotProduct(crossProduct(direction_of_approach, [0, 0, 1]), ball_location - car_location))
Vector car_to_target_perp = normalize(crossProduct(car_to_target, [0, 0, side_of_vector]))
Vector adjustment = angle(flatten(car_to_target), flatten(direction_of_approach)) * magnitude(flatten(offset_ball_location - car_location)) / 3.14
Vector final_target = offset_ball_location + (car_to_target_perp * adjustment)
```

* You will need to implement your own sign. This returns -1 if the value is negative, 0 is the value is 0, and 1 if the value is positive.
* You will also need to implement your own flatten and angle functions. Flatten makes the z value of a vector equal to 0. [See here to learn how to find the angle between two vectors](https://onlinemschool.com/math/library/vector/angl/). *Many example bots, including the ones for Python and Java, already have vector classes that have implemented this for you!*

***THIS TUTORIAL IS A WIP***



