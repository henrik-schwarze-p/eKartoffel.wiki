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

