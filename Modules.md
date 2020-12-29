Most of the flight code is organized in modules. This page describes the essential functions of a module and how these functions are called.

### What exactly is a Module?
To get an idea of what a LibrePilot module looks like, you can take a look at the Example module (flight/modules/Example), specifically example.c:

``` c
#include "openpilot.h"
#include "examplemodevent.h"
#include "examplemodperiodic.h"
#include "examplemodthread.h"
 
void ExampleStart(void)
{
    ExampleModPeriodicInitialize();
    ExampleModThreadInitialize();
}
 
void ExampleInitialize(void)
{
    ExampleModEventInitialize();
}
MODULE_INITCALL(ExampleInitialize, ExampleStart);
```

As you can see, a module is just a bunch of code that must contain three essential things:
| Function  | Description |
| :---------- | :-------- |
| Initialize Function | This function is called by the System module on startup. It usually contains all the initialization code neccessary for the module to work, as the name suggests. |
| Start Function | Another function called by the System module on startup, just a few lines after all the module initialization functions are called. This function usually contains code to set up Tasks (aka Threads). |
| MODULE_INITCALL | In order for the above two functions to get called, a module must call the MODULE_INITCALL macro. This will be described further in the next section. |