The entity API may be used to create entities within the engine. To create an entity:
```lua
local handle = entity.create("Rock", 0, 0)
```
The first parameter is the class from which the entity is to be created, and the next two are entity's initial x and y coordinates. The implication of this is that the class in question, "Rock", must be known to the engine. To define a class:
```lua
classes["Rock"] = {
    onCreate = function(this)

    end,

    onUpdate = function(this)

    end,
    
    onDestroy = function(this)

    end
}
```
A class is basically just a table that contains unique event handlers. The only callback necessary in the table is onCreate, the others are optional (and should be left out if the are empty, as function calls have performance overhead).

The 'this' parameter passed to each event handler in the class is each an instance created from the class, so that it can be passed to other functions in the entity API.