The entity API may be used to create entities within the engine. To create an entity:
```lua
local handle = entity.create("Rock", 0, 0)
```
The first parameter is the class from which the entity is to be created, and the next two are entity's initial x and y coordinates. The implication of this is that the class in question, "Rock", must be known to the engine. To define a class:
```lua
classes["Rock"] = {
    onCreate = function(this)

    end,

    onUpdate = function(this, dt)

    end,
    
    onDestroy = function(this)

    end
}
```
A class is basically just a table that contains unique event handlers. The only callback necessary in the table is onCreate, the others are optional (and should be left out if they are empty).

Each entity created from the defined class will be passed via the `this` parameter to the corresponding functions defined in the class table when an event occurs.

The additional parameter `dt` for `onUpdate` holds the delta time between update loops, because the engine does not use a fixed time step for logic updates. The logic loop runs in its own thread, and is therefore independent of frame rate, but you can use system.setLogicUpdateLimit(microseconds), which calculates and inserts a delay between logic updates and can be used to establish a fixed time step.