This page will describe how we synchronize user's input events.

We chose to sync the input events rather than all the objects' states because the input events are more organized (buttons/mouse events/etc) than various kinds of objects (3D models, 2D lines, etc).

However, if any user joins after the input happened, the relevant information is missing.

We separate the workflow into two parts: the event owners and other users.

1) The event owner makes some changes locally through an input device. (Now we support VR trigger button.)

2A) The event owner handles the input event locally. See function ```updateController``` in ```renderListScene.js```.

2B) In the meantime, ```updateInputSources``` will be called every frame and ```updateButtons``` inside the function will be executed for each controller. This function will check if any button state changes and send a corelink message with type ```event``` including button name and operation type.

3B) ```event``` is handled in ```event.js```. Now we have operation (press, drag, release) for left trigger and right trigger, see ```input_event_handler.js```

4B) function ```onPress```, ```onDrag```, and ```onRelease``` are called inside ```input_event_handler.js``` which are the same function that event owner uses to call in function ```updateController```.

After all, if all the input events go through VR controllers and use function ```onPress```, ```onDrag```, and ```onRelease```, things are consistent. Besides, more operations and button types could be supported by adding handling functions in ```input_event_handler.js``` and insert into ```event.js```