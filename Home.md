Welcome to the GFraMe v3 wiki!

GFraMe is a game framework written in C. Although writing a game in C might seem
like a daunting task, this framework, with its documentation and various
examples<sup name="foot_1">[1](#back_foot_1)</sup>, tries to ease process and
help people understand the inner workings of game engines.

Since it's written in C, it can easily be ported for any modern platform. For
example, there's the
[Android NDK](http://developer.android.com/tools/sdk/ndk/index.html). Not to
mention, since many game engines are written in C++, it's pretty safe to assume
that a C framework might compile for platforms targeted by those.

## Quick navigation

**TODO: Write about which sections to check when getting started**

## Planned features

This is a mixed list of feature's I've already implemented on GFraMe v2 and some
features that I want to add on v3. None of this is final until the next release
of the framework.

* **Virtual keys**: Decouple game input from the input method (keyboard, gamepad
etc).

* **Batched rendering**: Easy on RAM and VRAM, allows for up to 8192 sprites per
batch.

* **Sorted rendering**: Want to do a beat'em up? Sort on the vertical axis.
Pretty particle effects? Sort on the order they were spawned.

* **Event system**: Most of the framework's tasks will be issued through event.
There will also be a way for handling user-defined ones.

* **Multi-thread support**: Whenever possible, the framework will use most of
the hardware it's running on. If 120 FPS was already achievable in a single
core, I expected it to be away smoother now.

* **Better logging**: On GFraMe v2, there was usually no way to know exactly
what happened when things broke... It's time to fix that!

* **Control over used memory**: It hasn't been implemented on v2, but there
should be a way to control how many of each resource one required for a game...
Time to fix that and be ready to do some fun
stuff<sup name="foot_2">[2](#back_foot_2)</sup>.

* **Built-in synthesizer**: (c_synth)[https://github.com/SirGFM/c_synth] is
intended as the main method for loading and playing songs. Get perfectly-looped,
cool chiptune-ish songs in your game! (SFX is done through WAV, though)

* **Non-recursive quadtree for collision**: Easy on the stack and great for
handing control to the developer about how to handle collision.

* **Save file**: ...

* **File parser**: Code the engine, add levels afterward!

## How did it all start?

It all started in a distant past... August of 2014, actually. I got tired of
some limitations I found when trying to run Flash games at 60
FPS<sup name="foot_3">[3](#back_foot_3)</sup>. I had had some experience in
trying to write "game engines" in C++. Back in 2011 I tried to write one for
RPGs and then, later, shooters.

After failing to write my own
framework in C++ a few years back, and later writing 


<b name="back_foot_1">1</b> Those are still WIP, though... :( [↩](#foot_1)

<b name="back_foot_2">2</b> Look at (gendev)[https://github.com/kubilus1/gendev]
and maybe (this one)[http://www.coranac.com/tonc/text/toc.htm] (this is a
recent addition/idea, so who knows...). Also, (C.H.I.P.)[http://getchip.com/]
seems like a fun and interesting target...[↩](#foot_2)
<b name="back_foot_3">3</b> My last and main gripe was that input would usually
get dropped or happen a few frames later than it was supposed to. I didn't
actually investigate what caused that, so it might had been my own fault...
[↩](#foot_3)




It aims to be lightweight and user
friendly, enabling developers to "easily" port its game to various platforms.

Also, different from game engines (which are usually either closed-source or too
complex to be understood),

Different from its two predecessors, I intend to fully document the inner
workings of this framework.

Someday, I intent to keep the framework's full (and updated) documentation here. For now, there's only a explanation about the core concepts behind writing this library. Soon, I'll add a tutorial based on the port of my Ludum Dare #32 entry to this version of the framework (since it was build for the previous).
