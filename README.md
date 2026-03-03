# Assembly-project
Assembly project 'Guessing Game'

This is my project for the course Systems 1, it is an interactive graphical game. The language used is a custom 16-bit Assembly
ran on a simulator with memory-mapped I/O and interrupt support. The application demonstrates understanding of low-level programming concepts, including interrupt handling, memory-mapped I/O, stack management, and direct manipulation of video memory.

This project is an interactive, multi-level graphical guessing game. In each level, two different graphical objects are randomly generated and displayed on the screen. The player must determine which object appears more frequently on the screen and respond by pressing:
* 1 – first object
* 2 – second object

I've made custom graphical objects by redefining ASCII character bitmaps directly in video memory. Object placement is randomised, and generated positions remain within valid screen bounds. The program also checks whether a screen cell is already occupied before placing a new object, preventing overwriting and keeps visual consistency.
