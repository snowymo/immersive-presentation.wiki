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