
# About this project
This program was started as a tutorial for the course 253045a FX Simulation in the Master's course "Audiovisual Media Creation and Technology" at the Stuttgart Media University. The idea of this project is to have a possibility to look at implementations of the ideas presented in the course and the possibility to implement them yourself without the need of learning how to use a game engine, modify a modelling software or writing a renderer from scratch. In the end one should just be able to start this program and start programming right away without the need of learning a new programming language.

Of course also this program needs to be studied at first so that one knows how to navigate through it. Since it is a very small program however this shouldn't take as long as learning any other possibility mentioned.

Please keep in mind that this program is very far from finished. A lot of the conecepts are not yet implemented, the UI is not yet good and the performance can be improved in many areas. If you want to contribute to this project, please refer to the [Contributing](https://github.com/Joonnas/SimToolbox/wiki/Contributing) page and look at the [planned features](https://github.com/Joonnas/SimToolbox/wiki/Planned_features)

# How to use this project

## If you want to play around with simulations
Just start the executable and play around. Look at [Using the program](https://github.com/Joonnas/SimToolbox/wiki/Using_the_program) to learn about the possibilities.


## If you want to test your own algorithms (WIP)
If you want to write your own simulation code but don't want to write a renderer for it you can use this program to override the update methods and implement your own code which then is used to compute the behaviour of the simulations. Every Simulation Element has options to run your own code. The coding language will be C like language.

## If you want to see implementations
If you are interested in specific implementations of a physical simulation you can find it in the source code of this project. Most of the elements have their own classes with their own update method that holds the implementation of their behaviour. However, especially for simulations that interact with other objects, some of the logic is implemented in the PhysicsServer.

Don't worry if you don't understand the concepts at first. Take your time to go through the code until you understand it.

# What can you expect and what not
This program is designed so that it is easy to navigate through the code while still maintaining a high customizability and not using the most complex algorithms. This leads to higher computational cost.

You will be able to play around with simulation techniques and algorithms (especially if you learned about them in the course). However for more complex algorithms it might be advisable to search for a more advanced renderer.