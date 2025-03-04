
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

# ...

# Servers
Servers are used as singletons. That means that there is only one instance of that Server which is stored in a static variable. These servers are either used for drawing purposes (like the DrawingPen class) or if information about multiple objects is needed (e.g. the PhysicsServer).