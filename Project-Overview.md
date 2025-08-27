# Overview
## Goals
This project will develop a IR receiver driver for Linux on a RaspberryPi 4. The goal is to send command to the raspberry using an IR remote control. The commands will be handle by the driver and then send to registered user space applications. An user application should be able to register to the driver in order to get information when a button is pressed on the remote controller, using the information given by the driver the application can do specific task based on which button as been pressed (e.g. start playing music).  
The driver will light the led when it receive a command from the IR Receiver.

[[https://github.com/cu-ecen-aeld/final-project-BrianDelalex/blob/main/media/block_diagram.png|alt=block diagram]]

## Motivation
I plan to use this in my office by plugging the Raspberry to a TV, I'll be able to remotely start tasks like playing music, displaying some application for monitoring, etc... 

# Target Build System 
The Linux image will be compiled using Yocto.

# Hardware platform
RaspberryPi 4 that I'll provide.

# Open Source Projects Used
I'll use the IR_Commander arduino sketch to identify IR Control remote signals. Adafruit Tutorial IR Sensor - https://github.com/adafruit/Adafruit_Learning_System_Guides/tree/main/IR_Sensor

# Previously Discussed Content
I'll rely on the work that I've already done during assignments for Yocto.

# New Content
GPIO Driver development (Linux IRQ Handling, kthread, timer).  
Using SIGNAL for IPC (Inter Process Communication) between the driver and user-space applications.

# Shared Material
N/A

# Source Code Organization
Yocto repository will be hosted at https://github.com/cu-ecen-aeld/final-project-BrianDelalex  
Driver and sample application code will be hosted in a repository at https://github.com/BrianDelalex/simple-ir-driver

# Schedule Page
[Link to the schedule page](https://github.com/users/BrianDelalex/projects/1)

# Student Video Demos
[BrianDelalex's final project video page](https://github.com/cu-ecen-aeld/final-project-BrianDelalex/wiki/BrianDelalex's-Final-Project-Video)

# Future works
Adding a desktop environment to the target Linux.
Mapping actions to the different signals that the user-space application receive from the module.
