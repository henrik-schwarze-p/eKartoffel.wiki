Until now we have seen examples of applications where we react to touches in the toolbar. If the user touches the + sign in the toolbar, then we increment a countre, call the `repaint()` method and see how the screen is updated.

But many times we want to chage the state of the app without waiting for the interaction of the user. For example, we want to update a timer every second, or check the measurment of an electrode and take the corresponding action.

There is one function you can implement in your app that is called `timeSlice(int fg, frequency frequency)`. As the name implies, every app gets a time slice from eKartoffel by having this function called.

The function gets two parameters. The first one, indicates if the application is the one on the foreground, that is, if it is the one that has _access_ to the display. The second one is a sort of counter that helps you execute action every one unit of time.

The following example increments the counter every second:

```c
#include "Kartoffel.h"

namespace helloWorld {
    int counter = 0;

    void timeSlice(int fg, frequency frequency) {
        counter++;
        repaint();
    }

    void startScreen() {
        print(PSTR("Counter "));
        cprint(counter);
        toolbarAddHome();
    }
}
```

So you will see this screen increasing by one every second

![back.png](images/back.png)

Lets use now the frequency parameter to update the screen every minute:

```c
#include "Kartoffel.h"

namespace helloWorld {
    int counter = 0;

    void timeSlice(int fg, frequency frequency) {
        if (frequency.type == minute) {
            counter++;
            repaint();
        }
    }

    void startScreen() {
        print(PSTR("Counter "));
        cprint(counter);
        toolbarAddHome();
    }
}
```

The _frequency_ parameter saves you of keeping track of the time. The possible values are `second`, `minute`, `minute10`, `minute15`, `minute30`, `hour`, `day` and `month`.

# Drawing inside _timeSlice_

Try to avoid putting drawing code inside _timeSlice_. eKartoffel gives timeSlice total control of the screen to the apps when it calls _timeSlice_. So, this innocent code

```c
#include "Kartoffel.h"

namespace helloWorld {
    int x = 0, x2 = 300;

    void timeSlice(int fg, frequency frequency) {
        drawLine(x, 30, x2, 210);
        x += 10;
        x2 -= 5;
    }

    void startScreen() {
        toolbarAddHome();
    }
}
```

results in an application that draws on top of the screen.

![](images/bug.png)

You can avoid this by asking if the application is on the foreground before painting:

```c
#include "Kartoffel.h"

namespace helloWorld {
    int x = 0, x2 = 300;

    void timeSlice(int fg, frequency frequency) {
        if (fg) {
            drawLine(x, 30, x2, 210);
        }
        x += 10;
        x2 -= 5;
    }

    void startScreen() {
        toolbarAddHome();
    }
}
```

The preferred way to do this is putting the drawing code in the screen (where it should belong anyway), making the calculation in _timeSlice_ and calling repaint inside the function.

```c
#include "Kartoffel.h"

namespace helloWorld {
    int x = 0, x2 = 300;

    void timeSlice(int fg, frequency frequency) {
        x += 10;
        x2 -= 5;
        repaint();
    }

    void startScreen() {
        drawLine(x, 30, x2, 210);
        toolbarAddHome();
    }
}

```

# An example with pins

Consider an example app that turns a light (on pin 50) on when the PH of a probe is too acidic (the analog reading is under 300):

```c
#include "Kartoffel.h"

namespace phLamp {

    void timeSlice(int fg, frequency frequency) {
        if (analogRead(5) < 300)
            pmDigitalWrite(50, 1);
    }

    void startScreen() {
        toolbarAddHome();
    }
}

```

This code will work, with a granularity of one second.

# Cooperative Multitasking

eKartoffel can run many apps concurrently. As you can imagine, this is achieved by calling the _timeSlice_ function of each instance every second.

This kind of multitasking is called cooperative. Each app gets the control from the scheduler, and returns it when it is ready. This is very simple, but has a big drawback: if the apps fails to return control to the scheduler, the whole system hangs, including the _other_ apps.

You should always return inside _timeSlice_ as soon (and fast) as you can.

The following is an example of the last app written in an incorrect way. Although it will work, no screen update will ocurr, and no other apps will run.

```c
#include "Kartoffel.h"

namespace phLamp {

    void timeSlice(int fg, frequency frequency) {
        while (1)
            if (analogRead(5) < 300)
                pmDigitalWrite(50, 1);
    }

    void startScreen() {
        toolbarAddHome();
    }
}

```
