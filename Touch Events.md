![alt text](images/geometry.png)

```c
#include "Kartoffel.h"

namespace helloWorld {
    int  touched = 0;
    void startScreen();
    void selectSwitch(int param) {
        touched = param;
        goToScreen(startScreen);
    }
    void startScreen() {
        println(touched);

        // Geometry
        int x = 30, y = 25;
        int width = 60, height = 70;
        int cols = 3, rows = 2;
        int hGap = 40, vGap = 20;

        // Add invisible grid
        setColor(colorOrange);
        addButton(x, y, width, height, selectSwitch, 0, cols, rows, hGap, vGap, 0);

        // We drae the geometry
        int py = y;
        for (int y = 0; y < rows; y++) {
            int px = x;
            for (int x = 0; x < cols; x++) {
                fillRect(px, py, width, height);
                px += hGap + width;
            }
            py += height + vGap;
        }

        toolbarAddHome();
    }
}
```

Look at the _Desktop_ application for a good example.
