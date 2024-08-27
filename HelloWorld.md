# Hello World

eKartoffel is written mostly in C, with a bit of C++. A basic knowledge of C is needed, including pointer to functions (for the callbacks) and function prototypes (you have to have declared the function before it is used). Other than that, it looks very similar to other languages, like Java or Javascript.

Lets start with the following Hello World app. 

All apps in eKartoffel have 3 regions. An upper bar, where the name of the App and the time are displayed, the middle section, where your App should show its state and the toolbar on the bottom.


![hello world](images/helloWorld.png)

=== startScreen(void)

The code is quite simple:

[source,c]
----
#include "Kartoffel.h"

namespace hello_world {
    void startScreen() { <1>
        print(PSTR("Hello World")); <2>
        toolbarAddHome(); <3>
    }
}
----
<1> All eKartoffel apps are written using callbacks, that is, functions that are called when certain functionality has to be performed. The function that is called when a app goes to the 
foreground is `startScreen`. 
<2> *Very* important: Strings in eKartoffel always have to be static and stored in the code memory segment. Always use PSTR, if not, the App will crash. 
<3> This function adds a *home* button in the toolbar, when pressed, the application is no longer on the foreground, and the desktop is shown.

TIP: Apps are always active, not only when they are in the foreground. They get called every second to perform it business logic, but only one app can be on the foreground at a given time. In other words, only one app receives the UI events.