
- Window -> Gui -> Simulation Elements
- Servers

# General information
This project is made using... <br>
...GLFW for creating and managing windows regardles of the underlying operating system <br>
...OpenGL (with GLEW) for Rendering <br>
...DearImGui for the GUI <br>
...aMath for mathematical computations, vectors and matrices

# Entrance point and main loop
The entrance point is the int main function in the Main.cpp file which also holds the main loop which in turn calculates the deltaTime, framerates and invokes the update and render functions.

# Window and GUI
## Window
The main function creates a Window (code/gui/Window.h) which handles the creation and managing of the GLFW Window. The window class also handles the initialization of OpenGL, dearImGUI and the creation of the Gui class and the servers (see below).

The update function just propagates the update and deltaTime to the camera server and the GUI class instance.

The render function simply clears the screen and calls render on the GUI class instance.

## GUI
The GUI class handles the rendering and functionality of the GUI. It handles the creation, updating and deletion of Simulation Elements (see next chapter) and the calculation of the viewport for the Simulation Elements.

The render function creates a new ImGUI Frame, calls the function to render the Main Menu Bar and the function to render the New Element Window if needed. Then it goes through all Simulation Elements and renders its GUIs. Afterwards it gets the information for the viewport size and renders the GUI.

Lastly it calls the function to render the Viewport which in turn computes the position and size of the viewport and calls the render function on every Simulation Element.

The update method propagates the update to the Simulation Elements and deletes them if they are scheduled for deletion.


# Simulation Elements
Simulation Elements are split into two parts:
- The GUI which handles the infos
- The simulation elements themselves which handle the simulation computations

The GUI classes simply handle the rendering of the GUI for the corresponding Simulation Element and the propagation of the update and rendering calls to the Simulation Elements themselves. The GUI classes also handle the creation of their corresponding Simulation Elements.

The Simulation Elements handle their own rendering and computation of their behaviours.

There are the following Simulation Elements available:
- [ParticleEmitter](https://github.com/Joonnas/SimToolbox/wiki/ParticleEmitter)
- [Boids](https://github.com/Joonnas/SimToolbox/wiki/Boids)
- [CollissionShape](https://github.com/Joonnas/SimToolbox/wiki/CollissionShape)


# Servers
Servers are used as singletons. That means that there is only one instance of that Server which is stored in a static variable. These servers are either used for drawing purposes (like the DrawingPen class) or if information about multiple objects is needed (e.g. the PhysicsServer).

The following servers / singletons are available:
- [DrawPen](https://github.com/Joonnas/SimToolbox/wiki/DrawPen)
- [Camera](https://github.com/Joonnas/SimToolbox/wiki/Camera)
- [PhysicsServer](https://github.com/Joonnas/SimToolbox/wiki/PhysicsServer)