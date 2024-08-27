= Kartoffel Documentation
Kurt Schwarze <kurt.schwarze@icloud.com>
:description: The small eKartoffel documentation.
:library: eKartoffel
:idprefix:
:numbered:
:imagesdir: images
:experimental:
//:toc: macro
:toc: preamble
:toc-title: pass:[<h3>Contents</h3>]
:css-signature: demo
//:max-width: 800px
//:doctype: book
//:sectids!:
ifdef::env-github[]
:note-caption: :information_source:
:tip-caption: :bulb:
endif::[]

toc::[]

WARNING: A relay is a component that allows you to control higher voltage with your controller. With a relay you can turn a lamp off on certain condition, turn on a solenoid, and a long long etcetera. The problem is that if you make a mistake using a relay, you are dead. In eKartoffel, you should use a RC component. They are cheap, and more than that, they are secure. No way to die. Please, use them.

link::Dos.asciidoc[]

=== Graphics

eKartoffel can do simple graphics.

image::graphics.png[]

[source,c]
----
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
----

It is important to note that the method drawLine is very slow when the lines are not straight, that is, vertical or horizontal.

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

=== Singleton App Instance

The philosophy of eKartoffel is that one App should be as simple as possible, and deal only with one hardware component. If you want to handle many similar hardware pieces, you should create many instances of the same App. In objected oriented programming, you would think of an app as the class, and the instances as the objects of that class.

For example, if you have an App that measures the PH of an aquarium, and you would like to measure many aquarium concurrently, then you would be tempted to write code that could manage many analog ports, keep the configuration of each probe, etc. This would make the app difficult to write, difficult to operate, and also unflexible (see Scripting). The preferred approach is to write an app that can handle *one* probe very good, and then create *many* instances of this app, each one of them independent.

==== int cardinality()

If you want eKartoffel to avoid running more than one instance of one application, you have to implement the `cardinality()` function, returning `APP_CARDINALITY_ALWAYS_ONE` or `APP_CARDINALITY_MAX_ONE`

[source,c]
----
...
namespace hello_world {
    int counter=0;
	...

    void whenCreated() {
		...
		
	int cardinality() {
		return APP_CARDINALITY_ALWAYS_ONE;
	}
----


If you return `APP_CARDINALITY_ALWAYS_ONE`, then eKartoffel will create automatically one instance of the app when first powered on, it won't allow to delete it, nor to add a new instance of it. This is used by many default apps, that always have to be running (like the PortManager, or the Admin app).

On the other hand, if you return `APP_CARDINALITY_MAX_ONE`, you can delete the instance of the app, or create one instance, but not two.

In summary, there are three possibilities:

* APP_CARDINALITY_ALWAYS_ONE
* APP_CARDINALITY_MAX_ONE
* By deault, multiple instances.

=== Multiple Instance Apps

eKartoffel allows many instances of an app to be run concurrently. This presents a major problem, the declared variables are shared between all the instances. This may be ok sometimes, but normally you want each instance to have its own variable space. Fortunately, the mechanism is almost exactly the same as using persistent variables.

TIP: Persistent variables are automatically allocated for each instance, and not shared. Only variables that are volatile (in the RAM), have to be registered.

The following is a version where counter can have many instances, and the variables are volatile.

[source,c]
----
#include "kartoffel.h"

namespace counter {
    int counter;

    void whenPowered() { <1>
        counter = 0; <2>
    }
	
    void registerVars() { <3>
        mregister(&counter); <4>
    }

    void count(int param) {
	...
	
    void startScreen() {
		...
}
----
<1> When using variables in an app that can have many instances, they have to be initialized in the `whenPowered` function if they shouldn't be shared.
<2> The variable is assigned a value, in a normal way. 
<3> This function turns the variable into a variable that can have different values for *each* instance. 
<4> The funcion name is `mregister`, and it is overloaded, so that it can be called with different parameter types. 

==== registerVars() for multiple RAM variable instances

The variables that should not be shared, that is, the variables that should be owned by each instance, should be registered using `mregister`. A use case, would be a PH meter that averages the last 10 readings and shows that value. There is no use in putting those values in the EEPROM (as they change all the time), so it is better to put them in RAM. It is important that each of these values is *protected* for each instance, you don't want the values for different probes to be mixed.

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

=== Multitasking

eKartoffel offers the possibility to have many 

=== The Monitor

It is possible to use one microcontroller with eKartoffel to perform many tasks concurrently. For example, you could have one microcontroller measuring the PHs of 4 aquariums. As said before, the philosophy of eKartoffel is to write one app that measures the PH of one aquarium, and then have 4 instances of this app running concurrently.

The problem that arouses is how to show the information of all probes concurrently. If each instance is independent, and has no access to the others, how can you consolidate all the information in one screen?

The answer is the use of the Monitor app. 

image::monitor.png[]

The monitor asks each instance which information they want to show in a small portion of the screen (that is already small).

==== void monitor(int x, int y, int w, int h)

This function has to be implemented by each app that wants to show it state in the monitor. For example, the Water Alarm app shows a color rectangle in the monitor. Green if water is not being touch, red if it is.

[source,c]
----
void monitor(int x, int y, int w, int h) { <1>
    if (!configured()) { <2>
       setPrintX(x + margin);
       setPrintY(y + margin);
       setColor(colorWhite);
       drawString(PSTR("Not Configured"), x + margin, y + margin);
    }
    fillRect(x, y, w, h); <3>
    setColor(colorRed); <4>
    if (!touching())
       setColor(colorGreen);
    fillRect(x + 5 * margin, y + 2 * margin, w - 10 * margin, h - 4 * margin);
}
----
<1> The parameters represent a rectangle in the screen (x,y,x+w,y+h). Normally, the screen is splitted in 4 parts, but this could change in the future.
<2> If the instance is not configured (this is internal to that app), the message "Not configured" is shown in the monitor.
<3> The whole area is filled with the default background color
<4> A smaller rect is drawn, representing if water is being touched. `touching()` is a function that looks at the value of a digital port, connected to the water sensor.

=== Gluing

A big challenge for microcontroller apps is to provide the user with enough flexibility to use them in different scenarios. A big "monolithic" app can do probably one specific task very good. For example, a PH controller can open a valve if an aquarium water turns basic. If the user wants to also close another valve, then he should download a PH app that also allows to perform two actions when the water meets some criteria.

What happens if the user wants to open a valve when the PH is less than 7.0, but open another one when the PH is less than 6.0?

One can only hope that the creator of the app wrote an app so powerful that can be configured without end. The problem is, of course, that such an application would be big, difficult to write and configure, and probably difficult to understand.

One solution, is to clone the app in the store, and modify the C code to allow for needed tweaking. This is a possible way, but has itself at least two problems. The first, we could end with tens of different PH applications. The second, a user has to know how to write basic C code for this. That is not that bad, at least it is better than the complications of including a scripting language in eKartoffel.

But there is a third way to handle this problem: allowing some kind of interapp communication using a rule system.

The main idea is to create apps that are sensors or actors (when possible):

Sensors::
    These apps measure certain value(s), and provide *conditions* for the other apps. To name a few, a PH app could provide the following conditions: basic, alcaline, PH lower than some value, PH higher than some value or PH changed more than some quantity in the last 10 minutes.

Actors::
    These apps take actions, open a valve, send a sms, close a solenoid, write a value to an analog port, etc. For example, the solenoid app provides just two actions: turn a digital port on (or off) for at least n seconds.
	
eKartoffel allows the user to "glue" these apps using a rule system. For example, the user can specify rules like

- If the PH > 6.5
  * open the CO2 solenoid
- If the PH < 6.3
  * close the CO2 solenoid
  
If there are two PH apps, and two solenoids, one controller could manage two aquariums with the following rules:

- If the PH for 1 > 6.5
  * open the CO2 solenoid for 1
- If the PH for 2 > 6.5
  * open the CO2 solenoid for 2
  
That is, every app provides conditions independently from the other apps.

Conditions can be ANDed

- If the PH > 6.3
- If the PH < 6.5
  * release food 

will release food when the PH is in the range ]6.3,6.5[

eKartoffel provides all the scaffolding needed to allow apps to be used by the rule system.

=== Logging 

== API Reference

=== Screens

=== Drawing 

=== Logging

=== R
