Library maintains set of most common effects and filters. They are available through `gdx-vfx-effects` module.
All shaders are tested and should be compatible with all the official backends.

# Contributing to the library effects

Any contribution to the _Effect_/_Filter_ collection is highly appreciated.
Here are the different ways to support the project:

### Request for specific effect
If you feel that some common post-processing effect is missing in the library package, then you're welcome to put your request in form of a new [Issue](https://github.com/crashinvaders/gdx-vfx/issues). But please before submitting one, do a quick check and make sure there are no duplicate tickets on that topic.

Please add `[EFFECT REQUEST]` prefix to the issue's title.

### Improving existing effects
Most of the effects were adopted from the other libraries/sources. They may be not in the best shape and still could benefit from stability/performance improvements. You're very welcome to commit general improvements through [PR](https://help.github.com/en/articles/about-pull-requests).

Please add `[EFFECT IMPROVEMENT]` prefix to the PR's title.

### Submit your effect implementation
If you made an effort to construct your own effect and adapt it for the library, creating a PR with your code is a great way to contribute to the community. 

There are couple of requirements for the effect submission, please make sure your code respect them all:
 1. The effect code structure should follow the _Filter_/_Effect_ approach as described on this page.
 2. The effect should be tested and compatible with all the official LibGDX backends (including iOS and HTML ones). If you are limited on testing options and cannot validate the code for all the platforms - it's OK, you still can create PR and the code will be tested/refined by the maintainers prior being accepted.
 3. The effect should have common general usage to have a good justification to be included in the library's built-in effect package.
 4. Code style matches [the official LibGDX requirements](https://libgdx.badlogicgames.com/documentation/hacking/Contributing.html#code-style) (_Library's own formatter will be introduced later_).

Please add `[EFFECT SUBMISSION]` prefix to the PR's title.