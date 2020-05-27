The store is an autoloaded module which contains the game state. It centralizes the global data and allows game components to access it, or write it in a way that will notify related components.

State
-----

The game state contains API data, like systems, fleets, current player, but also shared data used by multiple components. For example, when you select a system on the map, several components must be aware of that, like the map (for highlighting), a details panel, whatever else.

### Read

To access the state from anywhere in the game, you just have to use ``Store._state`` : 

```gdscript
# store.gd

var _state = {
    # ...
    "my_value": "value"
}
```

```gdscript
# your_script.gd

func my_func():
    print(Store._state.my_value)
```

### Write

To update the game state, the best way is to call a setter in ``store.gd``. This setter will have two purposes : update the state value and emit a signal to the components using this value.

```gdscript
# store.gd

var _state = {
    # ...
    "my_value": null,
};

# declare the signal
signal my_value_updated(value)

func set_my_value(val):
    _state.my_value = val
    emit_signal("my_value_updated", val)
```

Connect the signal in the needed components : 

```gdscript
# my_reading_component.gd

func _ready():
    Store.connect("my_value_updated", self, "_on_my_value_updated")

func _on_my_value_updated(value):
    # do stuff
```

Then, in a component updating the value, you can call the setter:

```gdscript
# my_writing_component.gd

func _on_api_response(magic_stuff):
    Store.set_my_value(magic_stuff.data)
```
