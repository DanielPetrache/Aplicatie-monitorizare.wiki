Welcome to the Aplicatie-monitorizare wiki!

This desktop application was build using TkInter, Python's default GUI package. It was made to communicate through a Wi-Fi socket with a Raspberry Pi that transmits positional tracking data for a moving system, data that will be displayed using the appplication's GUI. It consists of the following windows:

1. The main application window

![](https://github.com/DanielPetrache/Aplicatie-monitorizare/blob/main/MainWindow.png)

From here the user can choose to activate the indoor tracking algorithm, the outdoor one, or to close the application. Regardless of choosing the indoor one, or the outdoor one, the application will present the user with the following windows:

2. The 3D graph window

![](https://github.com/DanielPetrache/Aplicatie-monitorizare/blob/main/3D_Graph.png)

Here the user can see a 3D graph which shows's the system's position in 3D space relative to it's starting position, data regarding it's speed on the North, East, Down axis, and at the bottom part of the window a warning message in case obstacle's are detected on the sides of the system.

3. The PyOpenGL window

![](https://github.com/DanielPetrache/Aplicatie-monitorizare/blob/main/PyOpenGL_Animation.png)

The last window is one that shows an animation made with PyOpenGL which shows the system's orientation relative to the North, East, Down axis.