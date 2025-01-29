Stages are built off of Gamemaker’s base room system. This does not mean that the room making system is 1 to 1 with making stages in MMXE. 

When creating a level, it is recommended to copy the slope test room. This room is barebones enough to not be clunky to edit but is still set up properly to prevent needing to set a new room up from scratch. 

Usually, tilesets do not provide collision. The slope test room does have a tileset with collision, so if needed the tileset can be kept yet hidden in the very bottom layer. 

If you wish to not have an invisible tileset hidden in the back layer, you can use collision blocks to make collision more easily and allows you to have the collision in the front layer instead. This is the recommended way to add collision, as evidenced by this method being used in every level with a boss in it.

If using the preferred level creation method, there should be some groups on the left side of the screen. These groups are leveled to keep all significant parts of the level seperate, such as the enemies, collectibles, hazards, and the player spawn. 

The camera works on a zone and trigger system. If a trigger touches the player, it will change the camera zone to the one set in the trigger. This will also adjust the death plane due to the fact that players will die from being a certain distance below the camera.

Triggers use the camera_id variable to determine what camera to change to. This must be set in the creation code section. Similarly, the camera_id variable must be set in the camera zone’s creation code in order to determine what trigger goes to what zone.

Boss doors also have a camera_id value, which also needs to be set. Boss doors also get a specific value for wether entering the door sends you into a boss battle, where if there is no boss the level ends and the player is kicked back to the title screen. 

In the stage’s creation code, you can set the background layer properties. Each background layer has an array of background images and a number.

The image is self explanatory, but the number is the speed the background moves in relation to the player. 1 means it moves with the player perfectly, 2 means that it moves faster than the player, and 0 means it never moves. 

You require both a bg_changer and a bg_area in order to make the backgrounds work properly. For each background you want to move independently of each other, you need another bg_area
