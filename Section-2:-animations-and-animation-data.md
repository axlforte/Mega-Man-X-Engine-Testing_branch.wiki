Animations are stored using animation_add() and animation_play() functions.

The format for animation_add() is as follows: The name of the animation, the frames of animation along with their length, and the point where they loop. A fourth possible argument defines the end of the loop, which changes the third argument to the start of the loop.

The actual frames of the animations are stored as an array of numbers, alternating between the duration of the frame and the image’s animation frame. The animations already made in the engine show them more clearly by placing every set of 2 numbers on their own line.

Having four arguments still plays the start of the animation, which makes starting animations easier because the loop will ignore the startup when looping. 
Animations are stored in sprites. Every new animation is stored within its own sprite.

Some animations are able to use an already existing sprite. This is done with the | character, which separates the animation name from the sprite it will pull the animation from. 

Sprites are stored using spr_[object name]_[animation name]. For example, a new animation for x where he slams the ground would possibly be named spr_x_slam. 
