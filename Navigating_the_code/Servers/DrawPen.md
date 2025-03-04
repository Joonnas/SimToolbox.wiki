The DrawPen is used to draw forms and polygons to the canvas. It is designed like a state machine which saves its current states (like color or stroke size) and uses this information when the draw functions are invoked.

The DrawPen uses one rectangle which it uses to draw lines and rects by scaling and rotating it accordingly. When drawing the outline of a rect the DrawPen draws four lines that make up the borders of the rectangle.

One can use the DrawPen like the following
```cpp
#include "Utils/draw.h"

//...

void doStuff() {
    DrawPen::get_singleton()->drawLine(aMath::Vec2(0.0, 0.0), aMath::Vec2(100.0, 100.0));
    
    DrawPen::get_singleton()->drawRect(aMath::Vec2(-100.0, -100.0), aMath::Vec2(50.0, 50.0));

    DrawPen::get_singleton()->fillRect(aMath::Vec2(100.0, -100.0), aMath::Vec2(50.0, 50.0), true);
}

//...
```