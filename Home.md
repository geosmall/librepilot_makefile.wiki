# LibrePilot System Architecture

Created by George Small
Last updated Dec 28, 2020

LibrePilot is an Open Source Avionics Solution for Unmanned Aerial Vehicles (UAV), Model Aircraft and other robots. It implements sensor fusion as well as fully configurable Steering, Control, Guidance and autonomous Navigation and runs on a flight controller circuit board. It interfaces with remote control receivers, GPS, IMU, Barometer and other sensors and controls a number of actuators such as brushless engines, navigation lights, buzzers, servos, etc...

## 1 Hardware Architecture

![](https://librepilot.atlassian.net/wiki/download/thumbnails/100523730/image2017-6-30_1-4-45.png?width=700&height=513)
Figure 1 Hardware Architecture

A typical UAV or Model Aircraft will be controlled by a human operator with a remote control transmitter. It’s signals will be received by some sort of receiver, which in some cases would directly control the actuators. In case of multicopers and other vehicles with augmented control, a flight controller sits in between to interpret the control commands, then runs control algorithms on the vehicle. For this it is fusing information from integrated sensors typically forming an Inertial Measurement Unit (IMU) as well as possible auxiliary sensors such as a GPS receiver. The controller then steers the actuators such as engine controllers and servos.

## 2 Software Architecture


![](https://librepilot.atlassian.net/wiki/download/attachments/100523730/image2017-6-30_9-40-31.png?version=1&modificationDate=1498808433609&cacheVersion=1&api=v2)