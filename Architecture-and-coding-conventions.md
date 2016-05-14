Before using a tool, one should understand it. **TODO** Expand this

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

**TODO** Explain why it's a static lib instead of a dynamic one (seems like a
safer option, but, perhaps, it needn't be like that...)

### Required constants

Here's a list of constants required by the template. They are included by the
template through GFraMe/template/gfmTemplate_const.h. If anywhere you need to
use any of those values (e.g., to check the game's dimensions), include that
header!

**TODO** Add list

### Required variables

**TODO** Add list

### Required functions

**TODO** Add list

## Parameters convention

## Memory, pointers, classes, function pointers, ...

