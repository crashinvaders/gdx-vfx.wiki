This page covers how you can incorporate `gdx-vfx` and Scene2D together.
There are two general cases how it can be done.

## 1. Apply effects to the whole `Stage`

This one is simple. If you want to process entire `Stage` scene, you should just wrap `Stage#draw()` into `PostProcessorManager` capture and apply effects chain. 

Here is how it may look:
```java
Stage stage;
PostProcessorManager manager;

void draw(float delta) {
    stage.act(delta);
    manager.beginCapture();
    stage.draw();
    manager.endCapture();
    manager.render();
}
```

## 2. Apply effects to the specific `Actor`.
This one is a bit more complicated as you cannot intercept specific `Actor`'s render method to capture rendering and apply effects, unless you wrap it into a parent `Group` and override `Group#render()` to put required `gdx-vfx` code here.

For the sake of this case the library is supplied with a couple of extra classes to deal with Scene2D.

#### `PostProcessorWidgetGroup`
It does exactly what described above, it wraps an `Actor` or `Group` and applies the chain of effects to it.
Also it comes with a couple of goodies packed it:
 1. You don't have to manage `PostProcessorManager` manually (create/dispose it). It will be done internally when `PostProcessorWidgetGroup` gets added or removed from the `Stage`.
 2. Internal `PostProcessorManager` will be also resized when needed to match the `PostProcessorWidgetGroup`'s size at all times.
 3. Internal `PostProcessorManager` is accessible through `PostProcessorWidgetGroup#getPostProcessorManager()`. This is how it can be configured and supplied with the _Effects_.

#### `IntegerRoundFillContainer`
If you're going for precise pixel rendering, you should consider wrapping `PostProcessorWidgetGroup` into `IntegerRoundFillContainer`. This is important, because when a _Manager_ uses `FboWrapper` to capture rendering, it always has integer size and this may mismatch with the float value bounds of the `PostProcessorWidgetGroup`, which will produce inaccurate rendering.

If that sounds a bit confusing, just consider always wrapping `PostProcessorWidgetGroup` with `IntegerRoundFillContainer` and you're good to go.

#### Code example

Let's have look at a simple setup, where we want to have two `Group`s, where `gdx-vfx` effects will be applied only to the one of those.

```java
Stage stage;
PostProcessorWidgetGroup postProcessorGroup ;
WidgetGroup widgetGroup;

void create() {
    stage = new Stage();

    // Create`gdx-vfx` group, where effects will be applied to its children actor hierarchy.
    postProcessorGroup = new PostProcessorWidgetGroup(...);
    Group integerFillContainer = new IntegerRoundFillContainer(postProcessorGroup);
    integerFillContainer.fillParent();  // Let our group fill entire stage.
    stage.addActor(integerFillContainer);

    // Create regular group, where any actors should be rendered as usual.
    widgetGroup= new WidgetGroup();
    widgetGroup.fillParent();  // Let our group fill entire stage.
    stage.addActor(widgetGroup);

    // From now on we have two root scene groups.
    //   * Any actors added to postProcessorGroup will be affected by the `gdx-vfx` effects.
    //   * Any actors added to widgetGroup will be rendered unaffected on top of processed postProcessorGroup.

    // Here's how effects can be added:
    postProcessorGroup.getPostProcessorManager().addEffect(...);
}

void draw(float delta) {
    // No any extra code required for rendering.
    stage.act(delta);
    stage.draw();
}
```