=== A Counter

Lets add a bit of interaction. This small applications counts how many times the toolbar button "+" is being pressed.

image::counter.png[]

[source,c]
----
#include "Kartoffel.h"

namespace hello_world {
    int counter=0;      <1>
    void count(int param) { <2>
        counter++;
        repaint(); <3>
    }
    void startScreen() { <4>
        print(PSTR("Counting:")); // PSTR is important!
        print(counter);
        toolbarAdd(PSTR("+"), count, 0); <5> 
        toolbarAddHome();
    }
}
----
<1> The variable to count the number of presses.
<2> Any function with the signature `void function(int param)` is called a *command* in eKartoffel. 
<3> A *command* can ask a screen to be updated, using the `repaint()` function.
<4> `startScreen` is called when the app goes to foreground *and* when the app is repainted.
<5> Here, a button with the label "+" is added. If pressed, the function `count` will be called with the parameter `0` (you could also omit the third parameter, 0 is passed by default). In this case, the parameter is not important. PSTR is important, if missing, eKartoffel will crash.

==== Commands

Commands are called when a button is pressed in the toolbar. The *param* parameter is not always used, but must be in the signature. Commands can change the screen . For example, a command `configure(int param)` could show a new screen with the calibration info and a toolbar adapted to calibration actions.