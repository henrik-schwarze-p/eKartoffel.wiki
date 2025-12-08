
Kartoffel offers the following dialogs:

- Choose an analog pin
- Choose a digital pin
- Enter a number inside a range
- Select an item from a set
- Configure a RC Switch

# Select an analog Pin

```c
#include "Kartoffel.h"

namespace helloWorld {
    char port=0;
    void startScreen();
    void pinSelected(int selected) {
        if (selected)
            port = selected;
        goToScreen(startScreen);
    }
    void selectPin(int param) {
        showAnalogPortDialog(port, pinSelected);
    }
    void startScreen() {
        print(PSTR("Current pin: "));  // PSTR is important!
        cprint(port);
        toolbarAdd(PSTR("Select pin"), selectPin);
        toolbarAddHome();
    }
}
```

![](images/select1.png)

![](images/select2.png)

![](images/select3.png)

![](images/select4.png)

## Shortcut

```c
#include "Kartoffel.h"

namespace helloWorld {
    char port=0;
    void startScreen() {
        print(PSTR("Current pin: "));
        cprint(port);
        toolbarAddAnalogPin(PSTR("Select pin"), &port);
        toolbarAddHome();
    }
}
```

# Select a digital Pin

```c
#include "Kartoffel.h"

namespace helloWorld {
    char port=0;
    void startScreen();
    void pinSelected(int selected) {
        if (selected)
            port = selected;
        goToScreen(startScreen);
    }
    void selectPin(int param) {
        showDigitalPortDialog(port, pinSelected);
    }
    void startScreen() {
        print(PSTR("Current pin: "));  // PSTR is important!
        cprint(port);
        toolbarAdd(PSTR("Select pin"), selectPin);
        toolbarAddHome();
    }
}
```

![](images/select5.png)

## Shortcut

```c
#include "Kartoffel.h"

namespace helloWorld {
    char port=0;
    void startScreen() {
        print(PSTR("Current pin: "));
        cprint(port);
        toolbarAddDigitalPin(PSTR("Select pin"), &port);
        toolbarAddHome();
    }
}
```

# Enter a number inside a range

```c
#include "Kartoffel.h"

namespace helloWorld {
    char number = 0;
    void startScreen();
    void numberSelected(int selected, long result) {
        if (selected)
            number = result;
        goToScreen(startScreen);
    }
    void selectPin(int param) {
        showNumPad(PSTR("Select a number"), number, 0, 100, numberSelected);
    }
    void startScreen() {
        print(PSTR("Current number: ")); // PSTR is important!
        cprint(number);
        toolbarAdd(PSTR("Enter number"), selectPin);
        toolbarAddHome();
}
}
```

![](images/select6.png)

![](images/select7.png)

![](images/select8.png)

![](images/select9.png)

```c
#include "Kartoffel.h"

## Shortcut

namespace helloWorld {
   char number = 0;
   void startScreen() {
        print(PSTR("Current number: ")); // PSTR is important!
        cprint(number);
        toolbarAddNumberDialog(PSTR("Enter number"), PSTR("Please enter a number"). &number, 0, 100);
        toolbarAddHome();
}
}
```

# Select an item from a set

```c
#include "Kartoffel.h"

namespace helloWorld {
    int  color = 0;
    void startScreen();
    void colorSelected(int selected, int success) {
        if (success)
            color = selected;
        goToScreen(startScreen);
    }
    const char* options(int index) {
        if (index == 0)
            return PSTR("Red");
        if (index == 1)
            return PSTR("Blue");
        if (index == 2)
            return PSTR("White");
        return 0;
    }
    void selectColor(int param) {
        showSelectDialog(PSTR("Choose color"), 2, options, colorSelected, 0);
    }
    void startScreen() {
        print(PSTR("Current color: "));
        cprint(color);
        toolbarAdd(PSTR("Select color"), selectColor);
        toolbarAddHome();
    }
}
```

![](images/item0.png)

![](images/item1.png)

![](images/item2.png)

- Configure a RC Switch

```c
#include "Kartoffel.h"

namespace helloWorld {
    RCConfig rcConfig;
    int  color = 0;
    void startScreen();
    void callback() {
        goToScreen(startScreen);
    }
    void selectSwitch(int param) {
        showRCDialog(&rcConfig, PSTR("Lamp"), callback);
    }
    void startScreen() {
        rcPrintConfig(&rcConfig, RC_WITH_TITLE);
        toolbarAdd(PSTR("Configure RC"), selectSwitch);
        toolbarAddHome();
    }
}
```

![](images/rc1.png)

![](images/rc2.png)

![](images/rc3.png)

![](images/rc4.png)
