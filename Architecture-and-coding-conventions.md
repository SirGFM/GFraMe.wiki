Before using a tool, one should understand it. **TODO** Expand intro

## Background on bad design decision

On previous versions, to display a single sprite on the screen, the developer
had to include a few headers (gframe.h, gfmSprite.h, gfmSpriteset.h), and the
resulting call tree was quite confusing: gfmSprite would call a function on the
main gframe module, which would then call the rendering function of the current
backend, which in turn would call functions on gfmSpriteset to acquire the
texture and the position of the tile to finally call the actual backend (either
SDL2 or OpenGL)and render the sprite...

Part of that confusion was caused by bad planning/designing. Initially, the
developer was to access the library only through the main gframe module
(gframe.h). However, as time went by, that objective was slowly forgotten in
order to finish the framework quickly.

Another decision that helped to add to the confusion was to try and make every
single "class" private and only modifiable through accessors. This can be
implemented in C by defining structs in '.c' files and using pointers elsewhere
to retrieve/use instances of that struct. The reasoning was to be able to modify
structs without having the recompile the game, only the shared library would
have to be updated. This, however, added a lot of unneeded function calls within
the framework. Even if those accessors were inlined for the release version (it
is compiled with -O3, after all), it caused the code to be way harder to debug
and read.

## Framework organization

To use GFraMe v3, only gframe.h is required to be included. The main context
should actually point to all available memory for the game, being responsible
to reserve memory whenever requested.

When instantiating a new object (e.g., a sprite), its memory should be requested
either on the temporary stack or on the permanent stack. Then, after
initializing it, its attributes may be accessed as indexes in an array. Those
indexes must be retrieved from the library and aren't guaranteed to be the same
on different platforms, nor on different versions of the library.

## Parameters convention

## Memory

## Basic usage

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

