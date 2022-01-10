# Overview
The is node will set the limits on it's parent Camera2D.  There are two ways to do this.  One is to set the Limit Reference Rect property to a ReferenceRect node.  The other is to obtain a reference to the CameraLimiter2D service and call the limit_camera() function.

To get a reference to this service you can use the ServiceMgr autoload.

    var camera_limiter: CameraLimiter2D = ServiceMgr.get_service(CameraLimiter2D)

## Properties
### Limit Reference Rect
Set this propety to a node (NodePath) to a ReferenceRect.

## Functions
### limit_camera(limit_rect: Rect2)
Sets the limit properties of the parent Camera2D.