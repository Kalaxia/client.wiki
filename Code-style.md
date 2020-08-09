# Code style

As a general rule follow the [official style guide](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html).
However [the code order](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html#code-order) between 12 and 16 are not strictly followed.

## Accessing children

the best way to get a node is to call the function using `$path` instead of `get_node("path")` however it is not possible to use `node.$path` as `$path` is a literal.
It is also a good practice to use
```python
onready var node = $path
``` 
There there is however a few inconveniences, let us compare some code.
Assume that we have a secene
```
Root
 |--Children
    |-- GrandChildren
    
```

Code 1:
```python
Extends Node

export(int) number = 0 setget set_number

onready var grand_children = $Children/GrandChildren

func _ready():
    _update_nodes()


func set_number(new_number):
    number = new_number
    _update_nodes()


func _update_nodes():
    if grand_children != null:
        grand_children.numer = number
```
this should be the most common code used. It has the advantages that it is easy to change the structure of the scene with minimal change in the code and that it still works. The inconvenience is that `grand_children` is only available after the node is ready meaning that we need to check that it is not null and in `_ready()` we need to call `_update_nodes()`.

Code 2:
```python
Extends Node

export(int) number = 0 setget set_number

onready var children = $Children

func _ready():
    _update_nodes()


func set_number(new_number):
    number = new_number
    _update_nodes()


func _update_nodes():
    if children != null:
        children.get_node("GrandChildren").numer = number
```

```python
Extends Node

export(int) number = 0 setget set_number

func _ready():
    pass


func set_number(new_number):
    number = new_number
    _update_nodes()


func _update_nodes():
    $Children/GrandChildren.numer = number
```

## Communication between node

If a node wants to communicate with one of its descendant the code inside the node can just call a method of the descendant.
Otherwise it is best to use signals.
If the game state is changed it is best to us the Store to modify the data and emits a signal.