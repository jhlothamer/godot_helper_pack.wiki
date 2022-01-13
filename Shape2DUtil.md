# Overview
This utility creates a polygon from certain Shape2D types.
## Functions
### static make_polygon_from_shape(shape2d: Shape2D, point_count:int = 100) -> Array:
Returns a polygon (array of points) for the given shape.

Only shapes that have area are handled: RectangleShape2D, CircleShape2D, ConvexPolygonShape2D, ConcavePolygonShape2D, CapsuleShape2D.

If the shape is not one of the above, the returned array will be empty.

The point_count argument is used making the polygon for the circle and capsule shape.

