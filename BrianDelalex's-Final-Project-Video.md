# Overview
This page provide's an overview of BrianDelalex contribution to the AESD Final Project.

# Video Outline
See the video [here](https://youtu.be/tHwzTuIHgPw)

The video demonstrates:
    The final circuit.
    Start of user-space application (test_application).
    Pressing button on the remote control:
        Blinks the LED.
        The signal is caught by the irdriver and sent to the user-space application (prints which button has been pressed).

# Challenges
My most difficult challenge when implementing this project were:

    Correctly handling GPIO interrupts.
    Adding a circular buffer implementation that fits my needs.
    Identifying every signal was a long and repetitive task.

# Lessons learned
The most important topics I learned from this project were:

    Interrupt handler must be executed fast to enable back interrupt as soon as possible. 
    Debugging a Linux kernel module is complicated.
    Kernel level development require to be meticulous but feels really rewarding at the end.
