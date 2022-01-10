# Overview
This node shakes its parent Camera2D. To use the CameraShake2D, first obtain a reference it with ServiceMgr autoload and call the shake_camera() function.

var camera_shake: CameraShake2D = ServiceMgr.get_service(CameraShake2D)
camera_shake.shake_camera(0, 1.0, 10.0)

The parameters of the shake_camera() function are described below.


## Properties
### Use Simplex Noise
Flag indicating if simplex noise should be used. This is to smooth out the shake motion. This flag is set by default. If not set, then shake motion will be governed by random functions.
### SimplexNoiseSpeed
The speed of change for the simplex noise input.
### Max Rotation Degrees
Maximum rotation applied to camera during shake. Default is zero, meaning by default no rotation occurs.
## Functions
### shake_camera(priority: int, duration_seconds: float, amount_pixels: float)
Starts the camera shaking for the given duration and amount if the priority is greater than any currently running camera shake.
