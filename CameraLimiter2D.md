# Overview
The is node will set the limits on it's parent Camera2D.  There are two ways to do this.  One is to set the Limit Reference Rect property to a ReferenceRect node.  The other is to obtain a reference to the CameraLimiter2D service and call the limit_camera() function.

To get a reference to this service you can use the ServiceMgr autoload.

    var camera_limiter: CameraLimiter2D = ServiceMgr.get_service(CameraLimiter2D)

## Properties
### Limit Reference Rect
A ReferenceRect node that defines the limit rectangle.  This is used to set the parent Camera2D's limits when the scene is loaded.

## Functions
### limit_camera(limit_rect: Rect2)
Sets the limit properties of the parent Camera2D.  Use this function to set the limit after the scene has already loaded.