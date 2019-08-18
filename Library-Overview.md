The library aims to provide simple yet flexible framework to work with post-processing effects in a LibGDX application.
On top of it, there is a bunch of most common out-of-the-box effects included in the library. So it would be nice and simple to pick up the library and start using it straight away, as well as have these effects as a good reference to create your own ones.

## Library architecture
There are 3 core building blocks in the library's code, that help to organize the structure.

#### 1. [`PostProcessorFilter`](https://github.com/crashinvaders/gdx-vfx/blob/master/gdx-vfx/core/src/com/crashinvaders/vfx/PostProcessorFilter.java) aka _Filter_

Serves as a shader effect wrapper. Sort of an interface between GLSL code and Java.
Main purpose is to create and manage shader's state, update uniforms, bind textures, expose getters/setters to the Effect classes, etc...

_Filters_ usually implement a singe-pass shader effect. It can be reused in composition with other _Filters_ to create complicated _Effects_ (e.g. [`BloomEffect`](https://github.com/crashinvaders/gdx-vfx/blob/master/gdx-vfx/effects/src/com/crashinvaders/vfx/effects/BloomEffect.java) mix three different _Filters_ together). 

#### 2. [`PostProcessorEffect`](https://github.com/crashinvaders/gdx-vfx/blob/master/gdx-vfx/core/src/com/crashinvaders/vfx/PostProcessorEffect.java) aka _Effect_

Is a high level controller over the effect.
Doesn't directly deal with shaders, but does this through _Effect_ classes by managing their instances internally.

An _Effect_ may compose multiple _Filters_ to compose them together to achieve complex result.

#### 3. [`PostProcessorManager`](https://github.com/crashinvaders/gdx-vfx/blob/master/gdx-vfx/core/src/com/crashinvaders/vfx/PostProcessorManager.java) aka _Manager_

The main class of the library. Does scene off-screen capture and applies _Filters_ to it.
A _Manager_ maintains post-processing _Filter_ queue, so all the required _Filters_ should be added the _Manager_ in order to be applied to the scene.

## Implementation specifics

The library impose you to use [`FboWrapper`](https://github.com/crashinvaders/gdx-vfx/blob/master/gdx-vfx/core/src/com/crashinvaders/vfx/gl/framebuffer/FboWrapper.java) class over regular `FrameBuffer` whenever you need to deal with the off-screen rendering during capturing or applying effects chain stages. Please read about `FboWrapper` justification on [this page](Why-FboWrapper?).
