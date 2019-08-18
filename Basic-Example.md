The most simple and basic library usage approach is illustrated below. Please read out all the comments along with code to get the better idea what and why happens.

```java
import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.Pixmap;
import com.badlogic.gdx.graphics.glutils.ShapeRenderer;
import com.crashinvaders.vfx.VfxManager;
import com.crashinvaders.vfx.effects.BloomEffect;

public class VfxExample extends ApplicationAdapter {

    private ShapeRenderer shapeRenderer;
    private VfxManager vfxManager;
    private BloomEffect vfxEffect;

    @Override
    public void create() {
        shapeRenderer = new ShapeRenderer();

        // VfxManager is a manager for the effects.
        // It captures rendering into internal off-screen buffer and applies a chain of defined effects.
        // Off-screen buffers may have any pixel format, but for the better effect mixing
        // it's recommended to use values with an alpha component (e.g. RGBA8888 or RGBA4444).
        vfxManager = new VfxManager(Pixmap.Format.RGBA8888);

        // Create and add an effect.
        // VfxEffect derivative classes serve as controllers for the effects.
        // They usually provide some public properties to configure and control the effects.
        vfxEffect = new BloomEffect(Pixmap.Format.RGBA8888);
        vfxEffect.setBlurPasses(32);
        vfxEffect.setBloomIntensity(1.2f);
        vfxManager.addEffect(vfxEffect);
    }

    @Override
    public void resize(int width, int height) {
        // VfxManager manages internal off-screen buffers,
        // which should always match the required viewport (whole screen in our case).
        vfxManager.resize(width, height);

        shapeRenderer.getProjectionMatrix().setToOrtho2D(0f, 0f, width, height);
        shapeRenderer.updateMatrices();
    }

    @Override
    public void render() {
        // Clean up the screen.
        Gdx.gl.glClearColor(0f, 0f, 0f, 1f);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

        // Begin render to an off-screen buffer.
        vfxManager.beginCapture();

        // Render some simple geometry.
        shapeRenderer.begin(ShapeRenderer.ShapeType.Filled);
        shapeRenderer.setColor(Color.PINK);
        shapeRenderer.rect(250f, 100f, 250f, 175f);
        shapeRenderer.setColor(Color.ORANGE);
        shapeRenderer.circle(200f, 250f, 100f);
        shapeRenderer.end();

        // End render to an off-screen buffer.
        vfxManager.endCapture();

        // Perform effect chain processing and render result to the screen.
        vfxManager.render();
    }

    @Override
    public void dispose() {
        // Since VfxManager manages internal off-screen buffers,
        // it should be disposed properly.
        vfxManager.dispose();

        // *** PLEASE NOTE ***
        // VfxManager doesn't dispose attached VfxEffects
        // on its own, you should do it manually!
        vfxEffect.dispose();

        shapeRenderer.dispose();
    }
}
```

![Result](https://i.imgur.com/qSaIEWD.png)