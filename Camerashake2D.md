# Overview
This node shakes its parent Camera2D. To use the CameraShake2D, first obtain a reference it with ServiceMgr autoload and call the shake_camera() function.

    var camera_shake: CameraShake2D = ServiceMgr.get_service(CameraShake2D)
    camera_shake.shake_camera(0, 1.0, 10.0)

The parameters of the shake_camera() function are described below.


## Properties
### Noise Speed Factor
The speed of change for the noise input.  Used to advance through noise values.
### Max Rotation Degrees
Maximum rotation applied to camera during shake. Default is zero, meaning by default no rotation occurs.
### Noise
Used for computing locations to move camera to to produce shaking.  This smooths out the shaking effect.  If not supplied, the locations are generated randomly.
## Functions
### shake_camera(priority: int, duration_seconds: float, amount_pixels: float)
Starts the camera shaking for the given duration and amount if the priority is greater than the currently running camera shake.
