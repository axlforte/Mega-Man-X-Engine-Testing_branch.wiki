Special weapons are the bread and butter of the megaman franchise. These weapons give the player a new way to defend themselves from enemies and defeat the bosses, though some games seem to have a lackluster set of special weapons. 

Each special weapon needs to be added to the very first enum in player_weapon_settings(). This will allow you to set them in the player variable script using the player_weapon_set() function. 

The player_weapon_set() takes 2 arguments, the index of the weapon and the enum of the weapon. The index is where the weapon appears in the selection order, and the enum allows other scripts to get the correct information to load the weapon. 

The next required action for making a weapon is to create a script for it. It is recommended to copy an existing weapon’s script, such as storm tornado or homing torpedo.

You should not copy a default weapon, such as x’s buster. These weapons are designed with a half charge shot, which special weapons do not have. Other weapons, such as zero’s saber, work on a unique system separate of the weapon mechanic and will be explained later. 

Once you have the weapon defined, you now need to create the projectile. Projectiles are children of he enemy object, but if you copy a projectile already designed to be created by the player, it will not damage the player.

Because projectiles are children of the enemy parent object, this means they can be given states. This can allow projectiles such as search snake and pharoah shot to be coded in the same way as enemies, along with being able to handle their own logic.
Once you have everything ready, you can assign the weapon to a character by using player_weapon_set. This takes a number and a weapon enum.

The number corresponds the the spot the weapon is in the quickswap lineup, and the enum corresponds to the weapon you want to use. For example, you would use weapons.search_snake to set the weapon slot to search snake.

While the weapon works perfectly fine, you may want to set a palette to the weapon. The texture plt_x_full corresponds to x’s palette, and the palette number corresponds with which palette from the top to go to. Palette 0 is the very top palette, and you count up to go down the palette texture.
