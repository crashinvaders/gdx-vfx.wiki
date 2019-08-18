Instead of regular LibGDX's `FrameBuffer` the library uses it's own `FboWrapper` to extend functionality and provide extra state management.

There are number of reasons for that decision:

## Bound frame buffer state
The first and the most important reason is to introduce the frame buffer binding stack management to the LibGDX context.

The problem here is `FrameBuffer` doesn't support what happens to be nested buffer drawing, when we want to draw into frame buffer while we're already drawing into another one. The implementation of `FrameBuffer` is simple, you call `FrameBuffer#begin()` and it configures OpenGL's context to draw to the buffer. When you're done, you call `FrameBuffer#end()` and it switches OpenGL's context back to the default buffer (the screen buffer).

Let's look at the practical problem. We have two off-screen frame buffers and different parts of the application intend to draw into them without any knowledge of each other. To simplify, this is how the order of drawing may look like:

```java
FrameBuffer buffer0, buffer1;

void render() {
    // Rendering happens directly to the screen.
    buffer0.begin();
    // Rendering happens into buffer0.
    buffer1.begin();
    // Rendering happens into buffer1.
    buffer1.end();
    // Rendering happens directly to the screen. <-- Here is where it breaks. As we expect to draw into buffer0 here.
    buffer0.end();
    // Rendering happens directly to the screen.
}
```

For the library like this, the problem is essential, as there are multiple isolated off-screen rendering stages, which are not aware of each other and need to bind/unbind their own frame buffers anytime.

To solve this, there should be some global context management code introduced to keep track of the stack of bound frame buffers. And that's why all the `FrameBuffer`s were wrapped into `FboWrapper`s for the library, to properly manage that state.

#### Current bound buffer tracking implementation.
For now there is no proper bound stack tracking implementation, but rather less reliable and simplified approach is used.

When you call `FboWrapper#begin()`, it remembers the previously bound frame buffer ID and restores it upon `FboWrapper.end()` call. This approach works for the most of the cases where there is properly organized structure of frame buffers and begin/end calls happens in order for the buffers and never collide with each other. But this solution falls apart when begin/end calls get mixed and collide. Here's an example:

```java
FrameBuffer buffer0, buffer1;

void render() {
    buffer0.begin();
    buffer1.begin();
    buffer0.end();    // <-- Here we'll get an error as this call will bind the screen buffer instead of buffer1.
    buffer1.end();
}
```

But for now, from my experience there is no real need to maintain stack tracking solution, as the case illustrated above is rather a good indication of wrong rendering order and you most likely is doing something wrong. But I might be wrong about it and that's why we are in the beta now, right? The situation about this case is open for discussion.