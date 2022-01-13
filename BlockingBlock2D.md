# Overview
The BlockingBlock2D node is designed to make level blocking for 2D scenes a bit simpler.  It takes the place of using a StaticBody2D and multiple CollisionShape2D nodes.

When you enable the Godot Helper Pack plugin in the project settings, you'll see the blocking_block_2d.tscn file added to the FileSystem dock's Favorites.  (For some reason you have to save the open scene to see this update in the favorites upon enabling the plugin.)

With your 2D game level scene open in the editor, just click and drag the blocking block scene from the favorites.  You can then use the handles to resize it or click and drag it into place.

## Features, Differences of Plain StaticBody2D/CollisionShape2D

1. Always visible.  (No need to check Debug -> Visible Collision Shapes)
2. Color of all blocks can be set via [this project setting](https://github.com/jhlothamer/godot_helper_pack/wiki/Godot-Helper-Pack-Project-Settings#blocking-global-color).
3. Color of block can be set individually (see properties)
4. Accepts a texture and same options as the NinePatchRect node.
5. Doesn't have to be a rectangle shape.  (Just set the Shape property as desired.)
6. Never shares Shape resource with other nodes.  (Helpful when duplicating nodes.)
7. Collisions always work even when the parent is not a CollisionObject2D (StaticBody2D, RigidBody2D, KinematicBody2D, Area2D).


## How Is This Better Than Using a StaticBody2D with multiple CollisionShape2Ds?
Clicking and dragging a file from the FileSystem dock is simpler than dealing with multiple CollisionShape2D nodes under a StaticBody2D.  When doing the latter you either add the CollisionShape2D node from the Scene dock or duplicate an existing CollisinShape2D node.  Those activities sound like they don't have a lot of steps or gotchas, and in the grand scheme of things they don't, but compared to using the BlockingBlock2D there are a few saved steps and avoided gotchas.  And when you're doing a lot of level blocking, the savings can add up.

To drive this point home let's compare the steps for these three.
<br>

|Add CollisionShape2D via Scene Dock                                                                                                                                                                                                          |Duplicate CollisionShape2D                                                                                 |BlockingBlock2D                                                                                                                                                                                                                                                                                    |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1. Select the StaticBody2D in the Scene dock<br>2. Click Add Child Node (plus button in Scene dock)<br>3. Search for the CollisionShape2D node and double click it<br>4. Assign a RectangleShape2D to it.<br>5. Drag/resize shape as desired.|1. Duplicate existing CollisionShape2D<br>2. Make Shape unique (gotcha)<br>3. Drag/resize shape as desired.|Click, drag from BlockingBlock2D from FileSystem dock<br>1. Click and drag the blocking_block_2d.tscn in Favorites to the scene<br>2. Drag/resize shape as desired.<br>-or-<br>Duplicate existing BlockingBlock2D node<br>1. Duplicate existing BlockingBlock2D<br>2. Drag/resize shape as desired.|

The main gotcha in all of this is step 2 for Duplicate CollisionShape2D.  I don't know how many times I've duplicated one, started resizing the new instance only to realize I'm changing the size of the original too.

Another gotcha is for adding CollisionShape2D via the scene dock.  As you edit shapes in the 2D editor, you're selecting the CollisionShape2D nodes.  You can accidentally add a new instance of a CollisionShape2D node as a child of another one because of this.  You have to remember to re-select the StaticBody2D node.  If you have a lot of walls/platforms that you're blocking out, this becomes a hassle.  With the BlockingBlock2D nodes you can have them being child/parent of each other and collisions still work.  Granted you'll want to clean it up, but at least it wont get in the way of trying out the level and making progress.

A minor gotcha is when adding CollisionShape2D via the scene dock, it's position is wherever the StaticBody2D node is.  If you always have small levels, no big deal here.  But if your level gets large and the StaticBody2D isn't visible at the part of the level you're working at, then you have to go find that new node and move it.  With the BlockingBlock2D node, you just drag it right from the FileSystem dock.

## How It Works
### Collisions Always Work
The BlockingBlock2D node is a CollisionShape2D node with a RectangleShape2D already assigned for the Shape.  So, how does it then have a collision when your run your game?  Simple.  It creates it's own StaticBody2D parent node if it needs to.
### Duplicates Don't Share Shape Resource
Unlike the CollisionShape2D node, the BlockingBlock2D node ensures that it's Shape resource is unique by duplicating it.  (Note:  this only happens at edit time, not when your game is running.)

## Properties
The BlockingBlock2D uses the ShapeDraw2D node to do draw the collision shape or apply a texture to it.  So, the BlockingBlock2D exposes all the same properties.  Please see the [ShapeDraw2D wiki page](https://github.com/jhlothamer/godot_helper_pack/wiki/ShapeDraw2D).  The following properties are unique to the BlockingBlock2D node.
### Use Global Color
When set to true, the global color, controlled by [this project setting](https://github.com/jhlothamer/godot_helper_pack/wiki/Godot-Helper-Pack-Project-Settings#blocking-global-color) is used for the shape color.  If not set, then the color of the shape can be set to something else.

Note that even if you change the Color property value, as long as this property is set to true, the change will have no effect and will eventually be undone.









