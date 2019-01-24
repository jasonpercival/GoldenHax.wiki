With this most recent update I have reworked the player movement scripts to use a combination of rigid bodies and velocities rather than manually translating positions so that I could take advantage of colliders and the physics engine. The first part of the level is now surrounded by edge colliders so that the player is bound into the walkable areas and cannot go past them. I also added a script to the Camera which will adjust the cameras horizontal position to track the players movement and allow the parallax scrolling to take effect.

In future updates I am hoping to implement colliders for the platforms and falling off edges into kill zone colliders to trigger death. I would also like to have the camera position adjust vertically in appropriate areas when the level moves up and down at certain points and only adjust positions when the player moves beyond the screen limits.

[Video Update](https://youtu.be/IGflS1HVXjk)
