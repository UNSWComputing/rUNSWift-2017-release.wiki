See also https://github.com/UNSWComputing/rUNSWift/wiki/Changing-the-camera-settings-using-monitor

This guide aims to give a brief overview of how we calibrate the Nao cameras, i.e. the `Camera Calibration` tab in Offnao.

It is not tested, just done by static analysis of the code, so might turn out to be wrong in places - please update as appropriate.

1. Settings like `top.exposure` are set in [runswift.cfg](https://github.com/UNSWComputing/rUNSWift/blob/ac8c6c2694c857741774665f80969d91fbee809c/image/home/nao/data/runswift.cfg#L24-L30)

1. Those settings are read into the `runswift` executable and placed on the blackboard in ?

1. The settings get copied from the Blackboard to a `CameraSettings` object in [NaoCamera.cpp](https://github.com/UNSWComputing/rUNSWift/blob/ac8c6c2694c857741774665f80969d91fbee809c/robot/perception/vision/NaoCamera.cpp#L203-L216)

1. Continuing in `NaoCamera.cpp`, the settings are applied via [setCameraSettings](https://github.com/UNSWComputing/rUNSWift/blob/ac8c6c2694c857741774665f80969d91fbee809c/robot/perception/vision/NaoCamera.cpp#L218-L248) and [setControl](https://github.com/UNSWComputing/rUNSWift/blob/ac8c6c2694c857741774665f80969d91fbee809c/robot/perception/vision/NaoCamera.cpp#L68-L104)

1. These most likely affect the `Raw Image` in the connection settings bar of Offnao, i.e. getting them correct is important.