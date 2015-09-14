This page explains a few of the core concepts behind the framework.

## The library's name

GFraMe stands for Game FraMework. It's quite a lame name when you
understand its reason, but it all started with my lack of creativity for
name and the stupid idea to suffix everything with 'gfm'. Then, I had to
create a name that would use that initials... or something like that.

At first, I planned to use that name only temporarily, but it has somewhat
grown on me... Of course, if I ever get a better name, I might still
change it.

## Function conventions

All functions follow the same convention. The return is always a 'gfmRV',
an enum that represents all possible return values. In most cases, the
return is either 'GFMRV_OK' on success or something else on failure. But
on function that has an boolean return (e.g., gfmSprite_didAnimationLoop),
there's actually two values considered 'successfull': 'GFMRV_TRUE' and
'GFMRV_FALSE'. **Note that those doesn't map to 1 and 0, as would normally
be expected.**

If the function returns anything (other than its return value), it must be
passed as an argument. Also, all arguments follow a certain order: the
first arguments are used for returning stuff, then comes the actual
object/context and then any other parameter. For example: in the function
```gfmRV gfm_loadAudio(int *pHandle, gfmCtx *pCtx, char *pFilename, int filenameLen);```
pHandle is the loaded audio's handle, pCtx is the game's context (where all
of the framework state is stored), pFilename is the name of the audio file
to be loaded and filenameLen is its length. Another example is
```gfmRV gfmSprite_update(gfmSprite *pSpr, gfmCtx *pCtx);```, in which
first comes the function's object (the sprite) and then the game's context.

There's another convention related to returned parameters. Whenever a
function returns a pointer to a newly allocated memory (through malloc), it
expects the argument to be pointing to NULL. If, on the other hand, a
function simply return a pointer that is stored elsewhere, it won't care if
the passed variable is overwritten.

E.g., all functions ```gfmRV <type>_getNew(<type> **ppCtx)``` expects *ppCtx
to be 0. But ```gfmRV gfmSprite_getChild(void **ppChild, int *pType, gfmSprite *pCtx);```
doesn't care if *ppChild isn't equal to NULL, since it's the returned pointer
is stored by the gfmSprite.

## Asserts

**TODO**

## OOP like design

Although this library is written in C, it tries to borrow some concepts from
object oriented languages. The idea was to enable modifications to be easily
made on the framework without users having to worry about it. To achieve
that, the a few decisions had to be taken. For one, there's no struct on the
framework's public API (i.e., on the headers it installs).

When a struct is defined on a header and that struct is modified, any code
that uses it must be recompiled, with the updated headers. But if, on the
other hand, the struct is defined on a C file and it's always allocated by
that same C file, the API only has to export the struct's definition and
a function that returns a pointer to the allocated struct. This way, any
modification on any struct only requires the shared library to be updated,
instead of also requiring the user's code to be re-compiled.

But in order to do that, every struct must have 'setters' and 'getters' for
all of its attributes.

Another interesting take on the OOP approach is related to collisions. -Since
it would be fun to implement (and render it afterward)- To make collision
detection more efficient, a quadtree is used. A quadtree is a tree in which
each node may have four children. After the number of objects inside a given
node exceeds a certain threshold, that node subdivide itself and sort its
"children objects". This way, only objects that are actually close to each
other are checked for collisions.

There was a small challenge to be overcome, though. The quadtree could have
been made to easily support all of the framework basic types (like
gfmSprite and gfmObject), but what about the user's custom types? There had
to be a way to collide everything as gfmObjects (since that's the most
generic/low level type) and then retrieve the "object's most specific object"
(i.e., the most specific "class") whenever two objects overlapped.

The solution is very similar to an actual object oriented approach. a
gfmObject has a void* to its child object, which must be interpreted according
to an integer type, also stored on the gfmObject. Since any gfmSprites is a
child of a gfmObject, there's a similar structure on the gfmSprite struct.

That way, it's possible to let the framework detect when two objects overlaps
but handle it on the user's application, considering the actual types.

**TODO: Rewrite the last four paragraphs and add images, to make things clearer**

## Backends

On the library's previous iteration, there were two ways of rendering the scene: delegating everything to SDL2 and letting it use whichever backend it wanted (e.g., OpenGL or DirectX) or it could be compiled using only OpenGL and some custom shaders. Those two modes were hardcoded on the library with '#ifdef'. I wanted to be able to easily select which backend the game uses, and have more backends (e.g., to support both mobile devices with OpenGL ES 2 and some lower and device, like my phone with Android 2.3). Also, I wanted a better way than having '#ifdefs' in the code. That's what the backends are for.

The only backend that already has more than one implementation is the gfmTimer. That backend is supposed to signal to the rest of the framework that a new frame should be issued. When using SDL2 on the Desktop, this is done through a thread (different from the main one) that wakes up every few milliseconds. The HTML5 backend runs on a single thread, though, and implements functions to manually send the event at the start of each frame, as well as delaying the next frame. Running on a single thread (and not on a infinite loop) was an imposed limitation from either emscript or asm.js (probably the latter), which required some workarounds.

Nowadays, the backends are compiled into the framework's shared library, which still isn't all that practical. In the future, a function to load a generic library could be added, in order to allow users to select which backend to use from the game's code. As of now, it's mainly used to support different targets (like building for desktop and for HTML5).