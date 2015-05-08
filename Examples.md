## Control camera in runtime

Put *TPPCam* component onto the main camera game object. Add reference to the player character that the camera will follow and adjust other *TPPCam* options.

![TPPCam component](https://github.com/bartlomiejwolk/tppcamera/blob/master/Resources/cover_screenshot.png)

Create another game object, attach box collider and two [Trigger](https://github.com/bartlomiejwolk/actiontrigger) components. In the *Action()* box you'll reference two *TPPCamSetter* components (see below).

![Triggers](https://github.com/bartlomiejwolk/tppcamera/blob/master/Resources/Wiki/Images/eg_triggers.png)

![Box Collider](https://github.com/bartlomiejwolk/tppcamera/blob/master/Resources/Wiki/Images/eg_box_collider.png)

Create two child game objects and attach *TPPCamSetter* to each of them. One will lower the camera when player enters box collider, the other will restore camera height after player exits box collider.

![Setters](https://github.com/bartlomiejwolk/tppcamera/blob/master/Resources/Wiki/Images/eg_setters.png)

Now run the game and walk through the box collider. Camera will smoothly lower its position to fly under the raised piece of architecture. Of course, setting the proper *TPPCam* and *TPPCamSetter* settings is up to you.