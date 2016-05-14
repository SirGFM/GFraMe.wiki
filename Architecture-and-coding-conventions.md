Before using a tool, one should understand it. **TODO** Expand intro

## Game template

GFraMe's first version (v0) didn't have any kind of "base game". Whenever a new
game was to be started, the developer would have to either re-write the main
loop (and assets loading) or copy it from a previous project and modify it.

For a long time, that was also the case for GFraMe v2. However, eventually a
(template)[https://github.com/SirGFM/GFraMe_game_template] was written. Whoever,
that template also didn't have any documentation, so it wasn't really useful for
anyone but the framework's developer. It was also heavily based on editing
headers, what wasn't really intuitive (nor practical, as it usually required a
clean build).

### How to add it to a project

Instead of using fork shenanigans to copy the project into its own repository,
there's now a *GFraMe_template.a*, which the game should be linked against. That
library expects a few user-defined functions, variables and constants. By
defining those, the developer might, for example, define the game's width,
height and FPS.

The template could had been done as a dynamic library, but then its semantics
would be somewhat different. Instead of *acting* as a starting point to write
a game, it would be "the expect entry point for all games written with GFraMe".
I may be over thinking things, though...

### Required constants

Here's a list of constants required by the template. They are included by the
template through GFraMe/template/gfmTemplate_const.h. If anywhere you need to
use any of those values (e.g., to check the game's dimensions), include that
header!

**NOTE** List still under development

* **const int gfm_width**: Game's width
* **const int gfm_height**: Game's height
* **const int gfm_buttonCount**: Number of virtual keys
* **const int gfm_textureCount**: Number of concurrently loaded textures
* **const int gfm_maxTextureWidth**: Maximum width of a texture
* **const int gfm_maxTextureHeight**: Maximum height of a texture
* **const int gfm_soundsCount**: Number of concurrently loaded sounds
* **const int gfm_soundMeanSize**: Mean number of bytes in a sound
* **const int gfm_maxSpriteCount**: Maximum number of sprites
* **const int gfm_maxObjectCount**: Maximum number of objects
* **const int gfm_maxHitboxCount**: Maximum number of hitboxes
* **const int gfm_extraMemory**: Amount of extra required memory, in bytes

### Required variables

**TODO** Add list

### Required functions

**TODO** Add list

## Parameters convention

## Memory

