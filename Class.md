# Tool's Classes

## Character 

### Variables

* Max Health : The maximum health the character has

* Speed : The movement speed of the character

* Abilities : It's an array of abilities the character will be able to use in play mode, to see what contains an ability, check [Ability](https://github.com/Naodo/HackAndSlashTemplate/wiki/Class#ability)

## Player

### Variables

## Enemy

## Ability 

### Variables

* Damage (Float) : The base damage the ability is dealing if it hits its target
* Range (Float) : The range of the ability 
* Radius (Float) : The witdh of the ability 
* Cooldown (Float) : The time you have to wait until you can launch the ability again 
* Ready (Bool) : The state of hte ability, if it can be launched or not
* Animation (Anim Sequence) : The animation played when the ability is launched /!\ The animation has to have a Hit Trigger, check "........." /!\