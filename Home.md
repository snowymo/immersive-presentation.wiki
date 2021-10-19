We will slowly add coding instructions for future developers. The entry javascript file is [immersive-pre.js](https://github.com/snowymo/immersive-presentation/blob/main/js/immersive-pre.js).

# Network
We are using server-based WebSocket design for synchronization and p2p design for audio transmission.

## WebSocket Design
1. WebSocket client is implemented in [websocket-client.js](https://github.com/snowymo/immersive-presentation/blob/main/js/util/websocket-client.js). function ```connect``` is designed for WebSocket connection setup, which includes the websocket [address](https://github.com/snowymo/immersive-presentation/blob/main/js/util/websocket-client.js#L82) and event [handler](https://github.com/snowymo/immersive-presentation/blob/main/js/util/websocket-client.js#L90). Especially for onmessage handler, we used [EventBus](https://github.com/snowymo/immersive-presentation/blob/main/js/primitive/eventbus.js#L63) for further process.
2. Each event has its own handler in [event.js](https://github.com/snowymo/immersive-presentation/blob/main/js/primitive/event.js). Currently, we have ```initialize```, ```join```, ```leave```, ```avatar```, and ```webrtc``` implemented.

### TODO
1. Implemente ```object``` in [event.js](https://github.com/snowymo/immersive-presentation/blob/main/js/primitive/event.js).

## WebRTC
The core functionality is mostly written in [voip-webrtc.js](https://github.com/snowymo/immersive-presentation/blob/main/js/util/voip-webrtc.js). We used the [official document](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) and this [article](https://www.dmcinfo.com/latest-thinking/blog/id/9852/multi-user-video-chat-with-webrtc) for reference.

### TODO
1. Record audio stream through webrtc API.
2. Replay with local audio files.

# Rendering
The rendering loop is located at [```onXRFrame()```](https://github.com/snowymo/immersive-presentation/blob/main/js/immersive-pre.js#L255).

## How to design the scene
```window.scene``` is created in the [beginning](https://github.com/snowymo/immersive-presentation/blob/main/js/immersive-pre.js#L31). All the objects to be rendered behave as child nodes of the root node (scene). We can load models here if we want our objects to become part of the scene.

## How to render the scene
The entry point of the scene renderer is located at [```window.scene.drawXRFrame(frame, pose);```](https://github.com/snowymo/immersive-presentation/blob/main/js/immersive-pre.js#L281).

## How to draw customize objects.
We can either customize inside https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/scene.js#L231 or create our draw calls in parallel.

## How to create a demo with renderList items
To create your own demo, go to the [scenes folder](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes), create your own demo javaScript from the [demo template](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/demoTemplate.js), and add your demo content in the [```this.display```](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/demoTemplate.js#L10). You can find an example of a rotating textured cube in the template. You can find the current texture images and add your own under [texture folder](https://github.com/snowymo/immersive-presentation/media/textures). For more functions and shapes you can use, please see [renderList.js](). You can also change the background environment of your demo by adding a GLTF model to [the GLTF folder](https://github.com/snowymo/immersive-presentation/media/gltf) and set the  [```this.background```](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/demoTemplate.js#L6) to the relative path of your .gltf in your demo script. 

After you are done with your demo, go to [mainScene.js](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/mainScene.js) and import your demo. Create a button for your demo by adding its name to [```window.demoNames```](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/mainScene.js#L167). This will create a variable called **demo*YourDemoName*State**. You can then use this to start/stop displaying your demo by calling the [```loadScene(demoName)```](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/mainScene.js#L81) and the [```stopScene(demoName)```](https://github.com/snowymo/immersive-presentation/blob/main/js/render/scenes/mainScene.js#L91) functions.