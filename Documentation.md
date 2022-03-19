Here's the Documentation of the Hack And Slash Template

# How to use it

First you'll have to Clone the repository on your computer

* Click on the "Code" button on the main page
* If you don't want the next updates of the project click "Download zip". Else click "Open on GitHub Desktop"

# Tools

## Introduction to classes

### Characters

A Character is an actor that represent the players or enemies, both share a lot a lot of behaviors, for example, an ability created for a player can be used by an enemy, you'll just need to specified the condition of launching the ability. 

If you want more information, check [Character](https://github.com/Naodo/HackAndSlashTemplate/wiki/Class#character)

### Player

A player is the actor the player will be controlling.

You can create your own by modifying "BP_Player" Actor or by creating a children of "BP_Player".

You will be able to set the abilities, like for enemies but you'll also need to define the inputs that trigger them.

If you want more information, check [Player](https://github.com/Naodo/HackAndSlashTemplate/wiki/Class#player)

### Enemies

An enemy is an actor controlled by an AI, the ability it'll use will be random according if the player is in range of the ability or not. 

You can create your own by modifying "BP_Enemy" Actor or by creating a children of "BP_Enemy".

If you want more information, check [Enemy](https://github.com/Naodo/HackAndSlashTemplate/wiki/Class#enemy)

## Controls 

Right Click : Move to the cursor position
Hold Right Click : Move to the direction of the cursor 
