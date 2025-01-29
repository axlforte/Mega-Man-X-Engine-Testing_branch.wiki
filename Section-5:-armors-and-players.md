If your project is not a remake of an early x game, you may be interested in making your own armor. There are a few important things to be careful of when making a new armor, including the sprites, the modifiers, the enum, and possible new abilities.

When making a new armor for a character, the sprites for their new armor follows the same naming conventions as the base sprites. This is different for if you plan to make an armor for x, because there is a different armor for the legs, boots, body, and head. This can be avoided if you wish, for example both versions of the ultimate armor are not separated by part and are instead a full sheet.

The specific sprite naming convention is spr_[character name]_[action name]_[armor name]_[part]. For example, the giga armor’s arm parts when dashing would be called spr_x_dash_giga_arms.

Making a new character is significantly harder than making a new armor. There are many more things that must be made for a new character to work. If a new character is desired, it is heavily recommended to simply reuse an existing character instead of creating it from scratch. This will avoid a large amount of possible errors but may also cause restrictions if you desire more than 4 characters.

New characters require every animation a regular character can perform, a variable definition script, an enum in the (locate this later) script, an animations script, and a character select graphic. 

The animation script is what defines the player’s animations. They work the same way as how the enemy’s animations work. The variable script defines default variables, such as walk speed, dash speed, jump height, and projectiles for the default buster. Every variable can be edited by armors, which are defined within their own armors script. All of these scripts are labeled scr_[character]_[script name].
