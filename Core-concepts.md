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

## Backends

**TODO**
