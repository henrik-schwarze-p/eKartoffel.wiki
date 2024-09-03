eKartoffel can do simple graphics.

![](images/graphics.png)

```c
#include "Kartoffel.h"

namespace helloWorld {
   void startScreen() {
       for (int i=0;i<30;i++)
           for (int j=0;j<15;j++) {
               setColor(colorFromRGB(i*8, j*10, 4*i));
               fillRect(i*10+5, j*10+20, 8, 8);
           }
       setColor(colorBlue);
       setPrintY(180);
       print(PSTR("Hello World"));
       setColor(colorRed);
       drawLine(85, 180, 300, 180);
       setColor(colorGreen);
       drawLine(85, 185, 300, 185);
       setColor(colorBlue);
       drawLine(85, 190, 300, 190);

       toolbarAddHome();
   }
}
```

> [!TIP]
> It is important to note that the method drawLine is very slow when the lines are not straight, that is, vertical or horizontal.

# Text primitives

To draw text, you can use the functions `print` and `println`, that draw strings on the screen.

By default, they start printing on the top left of the screen. `println` will go to the next line after it draws.

The functions are overloaded to work with ints, floats and strings. The strings have to be enclosed in the PSTR macro. If not, the app will crash.

To draw text at a given position, use the

```c
#include "Kartoffel.h"

namespace helloWorld {
    void startScreen() {
        println(PSTR("Line 1"));
        println(PSTR("Line 2"));
        print(PSTR("Line "));
        println(PSTR("3"));
        println(PSTR("This is a long paragraph, that spans many lines in the small controller's screen."));
        setBigFont();
        println(PSTR("Big FONT"));
        setStandardFont();
        println(PSTR("Normal font again"));
        setMargins(40, 10);
        println(PSTR("With left margin"));

        setPrintX(100);
        setPrintY(20);
        print(PSTR("At (100,20)"));
        toolbarAddHome();
    }
}
```

![](images/text.png)

## cprint and cprintln

When you open an app, eKartoffel clears the screen and call the startScreen function, to draw the interface. When the app asks to be repainted with the repaint method, eKartoffel doesn't clear the screen again, it just calls the current screen again to be redrawn.

This has two obvious advantages. The first, is speed. The second one, is avoiding flickering. THe controller is slow to paint, so erasing everything and then drawing means having a perceptible flicker.

But the problem is, of course, that you can overwrite portions of the screen on every repaint. Consider the following version of the helloWorld app:

```c
#include "Kartoffel.h"

namespace helloWorld {
    int counter=0;
    void count(int param) {
        counter++;
        repaint();
    }
    void startScreen() {
        print(PSTR("Counting:")); // PSTR is important!
        print(counter);
        toolbarAdd(PSTR("+"), count, 0);
        toolbarAddHome();
    }
}
```

The number 2 is drawn over 1 and over 0. And the resulting glyph is impossible to distinguish.


![](images/over.png)

To avoid this, use the function `cprint`, that calls `print` internally, but then erases the line until the end of the screen.

```c
#include "Kartoffel.h"

namespace helloWorld {
    int counter=0;
    void count(int param) {
        counter++;
        repaint();
    }
    void startScreen() {
        print(PSTR("Counting:")); // PSTR is important!
        cprint(counter);
        toolbarAdd(PSTR("+"), count, 0);
        toolbarAddHome();
    }
}
```

Every time the screen is drawn, the portion of the screen to the right of *Counting: * gets erased, before the *counter* value is drawn.

## Margins and Centering Text

## Styles

## Current position

## Performance

## Measuring text

# Drawing Pixels

# Colors



The standard font is optimize to be drawn fast, the *big* font, on the other hand, is pretty slow. Try to use only the standard font.

# Sizes

Some constants:

- `menuBarHeight`: the height in pixels of the menu bar.
- `toolbarHeight`: the height in pixels of the toolbar.
- `verticalResolution`, `horizontalResolution`: the size of the whole screen.
- `spaceSeparation()`: how many pixels are in a space character.