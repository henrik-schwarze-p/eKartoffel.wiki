Kartoffel is implemented in a mix of C of C++. It is mostly C code, using some features of C++ like function overloading and namespaces.

A question done by some people is why in Kartoffel the apps are not implemented using classes. It seems obvios to it like that, a class defines the app, and you can have one or more instances of it.

The main reason is that implementing callbacks in C is simpler than in C++. Secondary reason, is that persistent variable are context switched by the scheduler, so the advantage of one object per instance is diluted.

