Enemies are made using a state machine, which controls every action the enemy can do. Enemies are also given a unique enum that allows them to have their own states defined per enemy. 

The states have a unique variable called t which increments every frame. If you check for when t = 60, whatever is in that if statement will happen exactly one second after the state has been entered

The t variable is an integer, and will never have a decimal place. This allows you to check specific times instead of checking if after a specific time.

The boss parent object is a child of the enemy parent object, which means that any code you make with enemies can work with bosses. The boss parent object contains some built in states in order to facilitate this. 

Bosses contain the following states by default: idle, fall, dash, jump, and intro. If the dash and jump states are not disabled in a specific boss’s create function, it will appear to act like the preexisting boss Chill Penguin. Remember to disable it before creating new states.

Boss attacks are formatted in an interesting way. To add an attack into the random attack pool, you set attack_properties at the attack enum’s position to an array of 2 numbers (like attack_properties[chill_penguin.slide] = [½, 1/2])

The first number is the cost of the attack. you can think of it as a price to pay in order to use it. the second number is the amount of energy the boss regains, in decisions. so if the boss were to attack 3 times, it would gain energy equal to the second number 3 times.

Setting a boss attack to [2,0] will disable it. This is useful because bosses automatically try to use chill penguin’s slide and jump attacks because they are provided as default boss states.

States are changed with the State_set() function, which takes 3 arguments 

While State_set() does take 3 arguments, the first argument is the enum that actually points towards the state, while the second one changes the t variable at the start(so it doesn't start at 0) and the third argument is not needed. 

This basically means that you can only provide one argument, the state to change to, without really causing damage. Most of the time this is how you should use state_set.
