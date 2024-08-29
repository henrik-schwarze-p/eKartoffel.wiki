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

CPRINTC
