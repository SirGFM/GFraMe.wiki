In this first tutorial, it'll be explained how to create a window,
how to set the game base FPS and how the game loop should be coded.
Although not strictly necessary, reading the sections
[[Function conventions|Core-concepts#function-conventions]] and
[[Asserts|Core-concepts#asserts]] is highly recommended.

## GFraMe initialization

First, we have to retrieve a new context:

```
#include <GFraMe/gframe.h>
#include <GFraMe/gfmAssert.h>
#include <GFraMe/gfmError.h>Asserts

int main(int argc, char *argv[]) {
    gfmCtx *pCtx;
    gfmRV rv;

    // Since it will be alloc'ed on the function, it must be set to 0 beforehand
    pCtx = 0;
    rv = gfm_getNew(&pCtx);
    ASSERT(rv == GFMRV_OK, rv);
    // Now, initialize it
    rv = gfm_initStatic(pCtx, "com.github.sirgfm.gframe", "tutorial");
    ASSERT(rv == GFMRV_OK, rv);

    // Initialize the window, load assets, etc...
    [...]

    // If execution reaches here, everything ran succesfully
    rv = GFMRV_OK;
__ret:
    [...]

    return rv;
}
```

Quite some code, already, but it's still quite simple. Let's break
it down into small parts:

```
#include <GFraMe/gframe.h>
#include <GFraMe/gfmAssert.h>
#include <GFraMe/gfmError.h>
```

Those are the currently required includes. `gframe.h` has all of
the library's core functions. Most of a game's setup, loading
assets, playing audio, etc. is done through its functions. `gfmAssert.h`,
as explained in [[Asserts|Core-concepts#asserts]], has macros to help
handling errors. `gfmError.h` includes the enumeration gfmRV, so we
can correctly retrieve the return value of called functions.

```
    gfmCtx *pCtx;
    gfmRV rv;
```

`pCtx` is used to store the game (i.e., framework) context. Whenever
you want to issue/detect a new frame, handle events, update/draw
something you'll need this reference. `rv` is a variable required
by `gfmAssert.h` that should receive the value returned by any
function call to the library.

```
rv = gfm_getNew(&pCtx);
ASSERT(rv == GFMRV_OK, rv);
rv = gfm_initStatic(pCtx, "com.github.sirgfm.gframe", "tutorial");
ASSERT(rv == GFMRV_OK, rv);
```

Here, the context is alloc'ed by the library and initialized. The first
parameter to `gfm_initStatic` is the 'object' (as discussed in
[[Function conventions|Core-concepts#function-conventions]]), the second is a
"company identifier" and the last is the game's title. This "company identifier"
is used to define the game's package, if it's built to Android. On desktop systems,
it names a sub-folder where all logs/save files from games by that "company" are
stored. The last one is used as the window's title.

## Creating a window

With a initialized game context, creating a window is quite simple. The
following snippet shows how to initialize a 320x240 game with a 640x480
window.

```
rv = gfm_initGameWindow(pCtx, 320, 240, 640, 480, 0);
ASSERT(rv == GFMRV_OK, rv);
```

The second and third parameters are, respectively, the game's
backbuffer's width and height. That is the real resolution of the game.
The fourth and fifth parameters are the window's actual dimensions. The
library was written so it only resizes the game for integer factors (in
this case, it scales to x2) and it letter-box the rendered scene, if it's
smaller than the window. The last parameter controls whether the window
is resize-able by the user. That functionality still isn't implemented
on the library, though...

If you wanted to initialize the game in full-screen, the following
function should be used:

```
gfm_initGameFullScreen(pCtx, 320, 240, 0, 0);
```

Again, the second and third parameters are the backbuffer's dimensions; The
fourth is which resolution should be used and the last is the same (whether to
enable resizing or not). The number of resolutions and their dimensions can
be checked with the following two functions:

```
gfmRV gfm_queryResolutions(int *pCount, gfmCtx *pCtx);
gfmRV gfm_getResolution(int *pWidth, int *pHeight, int *pRefRate,
        gfmCtx *pCtx, int index);
```

## Setup FPS

Usually, I would first initialize the audio and load the assets. But since
I plan to leave those for later tutorials, I'll talk about how to set
the game's FPS.

**TODO**

```
rv = gfm_setStateFrameRate(pCtx, 60, 60);
ASSERT(rv == GFMRV_OK, rv);
```

```
rv = gfm_setFPS(pGame->pCtx, fps);
ASSERT(rv == GFMRV_OK, rv);
```

## The game loop

**TODO**

```
while (gfm_didGetQuitFlag(pCtx) == GFMRV_FALSE) {
    while (gfm_isUpdating(pCtx) == GFMRV_TRUE) {
        [...]
    }
    while (gfm_isDrawing(pCtx) == GFMRV_TRUE) {
        rv = gfm_drawBegin(pCtx);
        ASSERT(rv == GFMRV_OK, rv);

        [...]

        rv = gfm_drawEnd(pCtx);
        ASSERT(rv == GFMRV_OK, rv);
    }
}
```

## Cleaning up

## Putting it all together
