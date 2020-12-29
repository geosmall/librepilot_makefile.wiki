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
| ---------- | -------- |
| modules/   | Contains modules that comprise all the features of the flight code |
| pios/      | Contains PiOS, a hardware abstraction layer (HAL) |
| targets/   | Contains firmware and bootloader code for supported target boards.  Also, contains configuration options for each target (more details later). |

### Boot Process

| `diff
- text in red` |
| :------- |
|The following section is designed to give an overview of the files needed to boot LibrePilot. Unless you absolutely know what you're doing, you should not modify those files. If you do and flash the modified code onto your flight controller, you risk rendering it unusable, especially when modifying the bootloader. The files are simply mentioned to help you understand the boot process.|

Sometimes the best point for starting to learn about how a program works is the start of the program.

So, one of the first questions someone with any C/C++ experience is likely to have when they look at all those files and directories is: "Where is main()?"

The answer lies in the targets/ directory. Each processor (or, more precisely, each target board) has its own firmware and bootloader directories. So actually, there are two main functions, one for the bootloader and one for the firmware.

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```