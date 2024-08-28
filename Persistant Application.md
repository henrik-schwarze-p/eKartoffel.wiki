=== Persistent Variables

In the following code example,  the variable counter will be reset to 0 everytime the microcontroller is powered on. There is a mechanism in eKartoffel that will keep the value of a variable in the EEPROM. This is very handy in apps that have a configuration or many instances, and saves the user from a lot of work.

The use of persistant variables is almost transparent. There is no need to access the EEPROM directly, and only 2 functions have to be added, regardless of the amount of variables.

TIP: Persistent variables should not be changed frequently. Plan to change a persistent variable less than 10.000 times during the app *lifetime*. There is no problem reading the value of the variable as many times as you want!

[source,c]
----
#include "kartoffel.h"

namespace hello_world {

    int counter;

    void whenCreated() { <1>
        counter = 0; <2>
    }
	
    void registerVars() { <3>
        pregister(&counter); <4>
    }

    void count(int param) {
        counter++;
        repaint();
    }

    void startScreen() {
        print(PSTR("Counting:"));
        print(counter);
        toolbarAdd(PSTR("+"), count, 0);
        toolbarAddHome();
    }

}
----
<1> When using persistent variables, they have to be initialized in the `whenCreated` function. 
<2> The variable is assigned a value, in a normal way. The asignment to the EEPROM happens automatically.
<3> This function turns variables persistent ones. 
<4> The funcion name is `pregister`, and it is overloaded, so that it can be called with different parameter types. After this call, any change the counter variable will be persisted.

==== whenCreated()

This function will be called only once in the whole app lifetime. If the microcontroller is disconnected and connected again, this function won't be called. You can put more initialisation code here.

==== registerVars()

This function should only register variables (with `pregister` and `mregister`). This function will be called in the background constantly by eKartoffel to persist variables but also to do context switching. Don't write any business logic here (like ifs, or whiles!).