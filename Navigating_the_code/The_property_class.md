# Sharing information between GUI and Simulation Element

To share information between the GUI classes and the Simulation Element classes we can use the Property class. The property class is always used when we have some information that can be changed in the GUI (e.g. the amount of particles in a ParticleEmitter) and the corresponding Simulation Element class needs to know the change.

## The property class
The property class uses templates so that any variable type can be stored within this property class. The purpose of this class is to be able to detect when the value changes.

First, the class overrides the assignment (=) operator so that one can simply assign new values to it
```cpp
Property<float> my_property = 3.14;
```
To get a value (e.g. for an if statement) one has to call the get() function
```cpp
if (my_property.get() < 5.0) {/*do something*/}
```

One can also set a pointer to a function which should be called when the value changes. This can be done using lambda functions. In this project a lambda function is passed which in turn calls the real function (in the example below my_property calls the reset() function)

With the sync() function we can then test whether the value has been changed since the last time. If it is changed the sync() function will then call the specified function which handles the change. This will also automatically happen if the property is changed using the assignment operator. Unfortunately, with DearImGUI we have to manually call the sync() function as we will see later.

We can also remove this function again by calling the remove_onChange() function.

```cpp
my_property.set_onChange([this](float) {this->reset();});
my_property = 6.28;
my_property.remove_onChange();
```

We will also need the ability to get the pointer of the stored value, as well of the property itself. The first one is achieved by overriding the dereference (&) operator so that we get the pointer to the stored value.
The second problem is solved using the getPointer() function which returns the pointer to the property.
```cpp
&my_property; // -> returns pointer to the stored value
my_property.getPointer(); // -> returns pointer to the property
```

## Storing properties
Properties are created and stored in the corresponding Gui_Element classes (e.g. in Gui_ParticleEmitter.h). The corresponding Simulation_Element class stores the exact same properties as pointers (see e.g. ParticleEmitter.h).

To pass the properties from the Gui_Elements to the Simulation_Element classes the constructor of the Simulation_Elements take all the property pointers as parameters and sets its member variables with them.

## Using DearImGUI with Properties
Unfortunately, we can't just put our properties in DearImGUI functions, but we have to give it the pointer of the stored value underneath it. If we have e.g. the "emitting" property of the ParticleEmitter and want to create a Checkbox, we have to say

```cpp
ImGui::Checkbox("Emitting", &emitting);
```
We use the dereference operator, which is overridden, to get the pointer to the stored value. If we have specified an onChange function in the property then we need to call the sync() function afterwards. Otherwise it won't be called.
```cpp
emitting.sync();
```