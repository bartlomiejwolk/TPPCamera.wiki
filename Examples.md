## Control camera in runtime

Put *TPPCam* component onto the main camera game object. Add reference to the player character that the camera will follow and adjust other *TPPCam* options.

![TPPCam component](https://github.com/bartlomiejwolk/tppcamera/blob/master/Resources/cover_screenshot.png)

Create another game object, attach box collider and two *Trigger* components.

Create two child game objects and attach *TPPCamSetter* to each of them. One will lower the camera when player enters box collider, the other will restore camera height after player exits box collider.