This page covers how you can incorporate `gdx-vfx` and Scene2D together.
There are two general cases how it can be done.

## 1. Apply effects to the whole `Stage`

This one is simple. If you want to process entire `Stage` scene, you should just wrap `Stage#draw()` into `VfxManager` capture and apply effects chain. 

Here is how it may look:
```java
Stage stage;
VfxManager manager;

void draw(float delta) {
    stage.act(delta);
    manager.beginCapture();
    stage.draw();
    manager.endCapture();
    manager.render();
}
```

## 2. Apply effects to the specific `Actor`
This one is a bit more complicated as you cannot intercept specific `Actor`'s render method to capture rendering and apply effects, unless you wrap it into a parent `Group` and override `Group#render()` to put required `gdx-vfx` code here.

For the sake of this case the library is supplied with a couple of extra classes to deal with Scene2D.

#### `VfxWidgetGroup`
It does exactly what described above, it wraps an `Actor` or `Group` and applies the chain of effects to it.
Also it comes with a couple of goodies packed it:
 1. You don't have to manage `VfxManager` manually (create/dispose it). It will be done internally when `VfxWidgetGroup` gets added or removed from the `Stage`.
 2. Internal `VfxManager` will be also resized when needed to match the `VfxWidgetGroup`'s size at all times.
 3. Internal `VfxManager` is accessible through `VfxWidgetGroup#getVfxManager()`. This is how it can be configured and supplied with the _Effects_.

#### `IntegerRoundFillContainer`
If you're going for precise pixel rendering, you should consider wrapping `VfxWidgetGroup` into `IntegerRoundFillContainer`. This is important, because when a _Manager_ uses `VfxFrameBuffer` to capture rendering, it always has integer size and this may mismatch with the float value bounds of the `VfxWidgetGroup`, which will produce inaccurate rendering.

If that sounds a bit confusing, just consider always wrapping `VfxWidgetGroup` with `IntegerRoundFillContainer` and you're good to go.

**IMPORTANT NOTE:** _Please keep in mind, due to the current implementation `VfxManager` will render into the frame buffer with the size of `VfxWidgetGroup`. Which is not always matches the real screen resolution (e.g. if you use `Viewport` with pixel density different from the screen size)._

#### Code example

Let's have look at a simple setup, where we want to have two `Group`s, where `gdx-vfx` effects will be applied only to the one of those.

```java
Stage stage;
VfxWidgetGroup vfxGroup;
WidgetGroup widgetGroup;

void create() {
    stage = new Stage();

    // Create`gdx-vfx` group, where effects will be applied to its children actor hierarchy.
    vfxGroup = new VfxWidgetGroup(...);
    Group integerFillContainer = new IntegerRoundFillContainer(vfxGroup);
    integerFillContainer.fillParent();  // Let our group fill entire stage.
    stage.addActor(integerFillContainer);

    // Create regular group, where any actors should be rendered as usual.
    widgetGroup= new WidgetGroup();
    widgetGroup.fillParent();  // Let our group fill entire stage.
    stage.addActor(widgetGroup);

    // From now on we have two root scene groups.
    //   * Any actors added to vfxGroup will be affected by the `gdx-vfx` effects.
    //   * Any actors added to widgetGroup will be rendered unaffected on top of processed vfxGroup.

    // Here's how effects can be added:
    vfxGroup.getVfxManager().addEffect(...);
}

void draw(float delta) {
    // No any extra code required for rendering.
    stage.act(delta);
    stage.draw();
}
```