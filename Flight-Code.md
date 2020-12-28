This section aims to outline the architecture of the flight code (the code that runs on flight controllers).

On this particular page, we will first take a look at the directory structure so you'll know where to find what you're looking for. Then we'll look at how LibrePilot starts when the flight controller is powered on and which files are involved.

Directory Structure
The flight code lives inside the flight/ directory. Here is the structure of this directory:

```
flight/  
├──libraries/  
├──make/  
├──modules/  
├──pios/  
├──Project/  
├──targets/  
├──templates/  
├──tests/  
├──uavobjects/  
└──uavtalk/  
```

To get started with development and understand the basic structure there are only a few directories you'll likely need to know about (don't worry, details will follow):

| Directory  | Contents |
| ---------- | ----------- |
| modules/   | Contains modules that comprise all the features of the flight code |
| pios/      | Contains PiOS, a hardware abstraction layer (HAL) |
| targets/   | Contains firmware and bootloader code for supported target boards.  Also, contains configuration options for each target (more details later). |