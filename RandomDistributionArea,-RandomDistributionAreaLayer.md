# RandomDistributionArea, RandomDistributionAreaLayer

These two classes act together to randomly place clones or instances of nodes into a scene. This can be done in the editor and the results saved as part of the scene or can be done at runtime.

## Usage
### In Editor

- Add an RandomDistributionArea node to your scene and set it's area to the desired distribution area.
- Add one or more RandomDistributionAreaLayer nodes as children to the RandomDistributionArea node.
- Add nodes you want to distribute as children to the RandomDistributionAreaLayer node.
- - They must contain a global_position property
- Set the Distribution Radius property on the layer to define how tightly packed objects can be for that layer.
- Set the Object Radius property if using more than one layer and you don't want objects from different layers to overlap.
- - if objects overlapping is fine or desired set the Allow Layer Objects To Overlap property on the area to true
- Set the Distributed Clone Parent property on all layers.
- - Cloned objects will be added as children to this node.
- - Layers can use the same clone parent.
- Click the Populate Area Now property on the area node.
- - This will cause the area to be populated
- - This process could take a while depending on the size of the area, number of layers, etc.
- - Stats on the process will appear in the output listing how many nodes were cloned, etc.

### At Runtime
If you want to have the distribution process run during your game then set the area's populate_area_now property to true. You also must have checked the Allow Runtime Population property on the area.

## Seeing Original Layer Objects During Game
If you leave the Allow Runtime Population property of the area unchecked (false), then this will not be a problem as the layer nodes are deleted in this case. However, if you want to populate areas at runtime, you can set the original layer objects to be invisible. Cloned objects have their visible property set to true just after they are duplicated.

## RandomDistributionArea
This ReferenceRect node defines the area nodes are randomly placed in. As a ReferenceRect the rectangle defining the area can be updated visually in the editor.

### Properties

- **Num Samples Before Rejection** - The number of times an attempt to place an item about a spawn point is made before rejecting the spawn point for further consideration. This is used to speed up the placement.
- **Allow Layer Objects To Overlap** - Flag that causes the object overlap check to be skipped.
- **Allow Runtime Population** - Flag that allows random placement to occur during runtime. If flag is not set then the layer nodes are freed on startup.
- **Duplicate Nodes Limit** - Limit on number of nodes created by duplicating layer nodes.  This is to prevent too many nodes being introduced into a scene which would cause performance and other problems.  As soon as the final node count is found to be more than this limit, the distibution process is stopped and no new nodes are added to the scene.
- **Populate Area Now** - A pseudo property. Clicking it causes the distribution area to be populated in the editor.
- **Clear Area Now** - A pseudo property. Clicking it causes the distribution area to be cleared in the editor.

## RandomDistributionAreaLayer
This node contains information about the objects to be distributed into the area.

### Properties

- **Distribution Radius** - The minimum distance between cloned objects in a layer
- **Object Radius** - Radius of an object when checking for overlapping objects between layers. Overlapping objects are discarded unless the "Allow Layer Objects To Overlap" area property is set to true.
- **Distributed Clone Parent** - The node that the cloned objects will be added to.
- **Discarded Point Clone Parent** - If set, any object rejected because it overlaps with objects from other layers will be added to this node.
- **Scenes To Distribute** - Instead of adding child nodes directly to the layer node, you can add a list of scene file paths to this array and they will be loaded and instanced to generate objects to distribute in the area.






