# Character 

## Character is the parent class of Player and Enemy, so all the variables and methods it has can also be used by their children

## Variables

* Max Health : The maximum health the character has

* Speed : The movement speed of the character

* Abilities : It's an array of abilities the character will be able to use in play mode, to see what contains an ability, check [Ability](https://github.com/Naodo/HackAndSlashTemplate/wiki/Class#ability)

# Player

## Purpose

The Player Character will be the character controlled by the player, you need to have only one player character in the scene, adding more is useless and can bring bugs.

## Variables

# Enemy

The Enemy Charcter willbe a character controlled by a simple AI, You can have as many enemy as you want in the scene, they will always focus the player once it enters their aggro range.

## Variables

* Aggro Range (Float) : The range the enemy will start following and attaking the player, you can see it when you focus the enemy in edit mode

# Ability 

## Variables

* Damage (Float) : The base damage the ability is dealing if it hits its target
* Range (Float) : The range of the ability 
* Radius (Float) : The witdh of the ability 
* Cooldown (Float) : The time you have to wait until you can launch the ability again 
* Ready (Bool) : The state of hte ability, if it can be launched or not
* Animation (Anim Sequence) : The animation played when the ability is launched ⚠️ The animation has to have a Hit Trigger, check "........." ⚠️