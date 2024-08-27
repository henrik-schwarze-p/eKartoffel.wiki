=== Screens

The GUI of an App in Sketche is normaly composed of many "screens". You start at the start screen, and then you can jump to other "screens". For example, one screen can be the main screen, other the configuration and other can show the state.

Screens are functions that draw a complete UI (including the toolbar). This function receive no parameters. 

Screens are painted when you call the `repaint()` method. Which screen is active, is determined by the goToScreen(screenFn) method. eKartoffel remembers the "screen" where it currently is. You can use the function `currentScreenIs` to test which screen is being currently shown.

This example has two screens, that jump from one to the other if you click on the toolbar:

image::start_screen.png[]

The second screen doesn't even have a *Go Home* button.

image::screen_b.png[]

The code, as always, is very minimalistic:

[source,c]
----
#include "Kartoffel.h"

namespace helloWorld {

  void startScreen(); // this is C!
  void screenB();

  // Commands
  void setB(int param) {
    goToScreen(screenB);
  }

  void setStartScreen(int param) {
    goToScreen(startScreen);
  }

  // Screens
  void screenB() {
    print("Screen B");
    toolbarAdd(PSTR("Go to start screen"), setStartScreen);
  }

   void startScreen() {
       print("Screen A");
       toolbarAdd(PSTR("Go to B"), setB);
       toolbarAddHome();
   }
}
----

The advantage of having a command that jumps to the screen is that you can put some business logic in the function. But if you *just* want to change screens from the toolbar, you can use the toolbarAddScreen function, that is even shorter:

[source,c]
----
#include "Kartoffel.h"

namespace helloWorld {

  void startScreen(); // this is C!

  // Screens
  void screenB() {
    print("Screen B");
    toolbarAddScreen(PSTR("Go to start screen"), startScreen);
  }

   void startScreen() {
       print("Start screen");
       toolbarAddScreen(PSTR("Go to B"), screenB);
       toolbarAddHome();
   }
}
----