# Overview
This node moves it's parent node.  It's meant for quick experiments and prototyping.

If the parent is a CharacterBody2D, then the move_and_slide() method is used for movement.  Otherwise the parent's position is updated directly.

## Properties

|Property         |Description                        |Default |
|-----------------|-----------------------------------|--------|
|Movement Speed   |how fast to move the parent node   |400     |
|Up Action Name   |input action name for up           |ui_up   |
|Down Action Name |input action name for down         |ui_down |
|Left Action Name |input action name for left         |ui_left |
|Right Action Name|input action name for right        |ui_right|
|Follow Mouse     |parent node moved to mouse position|        |

