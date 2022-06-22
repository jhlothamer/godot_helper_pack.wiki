This class distributes a 2d mesh instances into a MultiMeshInstance2D node using the Poisson disc sampling algorithm.

## Usage

- Add a MultiMeshInstanceDistributionArea node to your scene and set it's area to the desired distribution area.
- Add the following nodes into the scene and assign them to the corresponding property on the MultiMeshInstanceDistributionArea node
- - MeshInstance2D (easiest way is to convert a Sprite node to this)
- - MultiMeshInstance2D
- - StaticBody2D (optional - only if you want a collision body for walls)
- Assign a Distribution Radius (can be done automatically - see below)
- Add Polygon2D nodes to carve out parts of the distribution to form paths/tunnels
- - This is optional
- - Add node group names to the Polygon2D nodes (see property list below for details)
- Select the MultiMeshInstanceDistributionArea node and then click the Distribution tool located in the bottom panel (along with Output, Debugger, etc.)
- Select operations from the menus at the top of the tool panel. (See next)

## Distribution Tool
Whenever a MultiMeshInstanceDistributionArea node is selected, the Distribution tool button will appear in the bottom panel of the editor. Clicking the button shows the tool UI. To use the tool, open up the menus and select the desired operation. Stats and status of the operation are displayed in the tool panel text box.

### Distribution menu
#### Distribute
Distributes the mesh instance into the multi mesh instance's mesh property. The texture from the MeshInstance2D is also assigned to the MultiMeshInstance2D's texture property.
#### Clear
Clears all instances in the MultiMesh.
#### Calc Compact Distribution Radius
Sets the Distribution Radius property based on a calculation of the mesh polygon to ensure that a distribution of that mesh leaves no empty spaces. This is nothing more than the minimum distance between the polygon points and the mid point of the polygon.

### Static Body Collision Polygons
#### Create Collision Polygons
Creates CollisionPolygon2D nodes under the static body (see Static Body 2d property). This is done by taking the rectangle formed by the MultiMeshInstanceDistributionArea and subtracting the exclusion polygons.

Note: The polygons as a whole must NOT be enclosed completely by the rectangle. There must always be a polygon that leads to the space outside the area. This is because polygons with holes are not supported currently by the Godot engine. (The navigation mesh/polygon can handle this but nothing else can at the moment.) If this is not done, then collision polygon will cover the entire area as one solid block. To enclose an area the addition of a separate static body to block up the unwanted tunnel will be needed.

#### Clear Collision Polygons
Frees all CollisionPolygon2D child nodes of the static body (see Static Body 2d property).

### Properties

- **Multi Mesh Instance 2d** - node path to the MultiMeshInstance2D node. Required.
- **Mesh Instance 2d** - node path to the MeshInstance2D node. Required.
- **Static Body 2d* - node path to the StaticBody2D node to be for wall collisions. Optional.
- Distribution Radius - the minimum distance between distributed mesh instances.
- **Exclusion Polygon Node Group** - Distribution points found inside any polygon that is in this node group will be excluded/discarded. Use this to cut out areas in the random distribution to form paths or any other open areas or to form space for non-randomly distributed game objects (buildings, etc.)
- **Static Body Only Node Group** - In addition to the Exclusion Polygon Node Group you can specify that a polygon is only used to carve up the static body area and not used when distributing mesh instances.
- **Distribution Radius** - The minimum distance between mesh instances.
- **Distribution Only Node Group** - In addition to the Exclusion Polygon Node Group you can specify that a polygon is only used when distributing mesh instances and not used to carve up the static body area.
- **Exclusion Polygon Group Node Group** - You can put Polygon2D nodes under a node with this group name and they'll be treated as if they have the Exclusion Polygon Node Group group name. This is so you don't always have to add this to all exclusion polygons.
