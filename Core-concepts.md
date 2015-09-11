This page explains a few of the core concepts behind the framework.

## The library's name

GFraMe stands for Game FraMework. It's quite a lame name when you
understand its reason, but it all started with my lack of creativity for
name and the stupid idea to suffix everything with 'gfm'. Then, I had to
create a name that would use that initials... or something like that.

At first, I planned to use that name only temporarily, but it has somewhat
grown on me... Of course, if I ever get a better name, I might still
change it.

## Function's arguments order and return value

**TODO**

## OOP like design

Although this library is written in C, it tries to borrow some concepts from
object oriented languages. The idea was to enable modifications to be easily
made on the framework without users having to worry about it.

To achieve that, the a few decisions had to be taken. For one, there's no
struct on the framework's public API (i.e., on the headers it installs).

When a struct is defined on a header and that struct is modified, any code
that uses it must be recompiled, with the updated headers. But if, on the
other hand, the struct is defined on a C file and it's always allocated by
that same C file, the API only has to export the struct's definition and
a function that returns a pointer to the allocated struct. This way, any
modification on any struct only requires the shared library to be updated,
instead of also requiring the user's code to be re-compiled.

But in order to do that, every struct must have 'setters' and 'getters' for
all of its attributes. 

**TODO**