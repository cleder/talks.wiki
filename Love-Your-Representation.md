[paranassus]

Embrace the power of `__repr__`
[python-representation.jpg]

There are two ways out that Python provides us with, out of the box, to convert an object into a string: `__str__` and `__repr__`.
`__str__` gets all the love, `__repr__` is a bit more obscure.
[love-string.jpg]

What is the difference anyway?

* `__str__` is meant to define the "informal" or user-friendly string representation of an object. It's used when you want to provide a human-readable description of the object.
* __repr__ is meant for the "formal" or unambiguous string representation of an object. It's used for debugging, development, and to represent the object in a way that could be used to recreate the same object.

Think of a Python object as a toy. When we want to describe this toy to someone, we can use two ways:

`__str__` is like giving a friendly and simple description of the toy. It's what we tell our friends when we want them to know what the toy looks like or what it does. It's like saying, "This toy is colourful and fun to play with!"
[toy-python.jpg]

`__repr__` is like giving a very detailed and technical description of the toy. It's what we tell someone who needs to know all the nitty-gritty details about the toy. A look under the hood.
[tech-python.jpg]

Out of the box, python provides an unambiguous representation.

```
>>> class Simple:
...     pass
... 
>>> simple = Simple()
>>> simple
<__main__.Simple object at 0x7f3d3b5fa230>
>>> 
```

That is not much help.

A better example is the `datetime` module.

```
>>> import datetime
>>> now = datetime.datetime.utcnow()
>>> now
datetime.datetime(2023, 11, 3, 18, 55, 45, 862092)
>>> 
``` 

Data classes provide a nice implementation.

```
>>> from dataclasses import dataclass
>>> 
>>> @dataclass
... class InventoryItem:
...     """Class for keeping track of an item in inventory."""
...     name: str
...     unit_price: float
...     quantity_on_hand: int = 0
... 
>>> ii = InventoryItem('python', 897)
>>> ii
InventoryItem(name='python', unit_price=897, quantity_on_hand=0)
```

[weird-python.jpg]

In the Python Standard Library, we also find some weird examples
```
>>> from enum import Enum
>>> 
>>> class DataType(Enum):
...     string = "string"
...     int_ = "int"
...     uint = "uint"
...     short = "short"
...     ushort = "ushort"
...     float_ = "float"
...     double = "double"
...     bool_ = "bool"
... 
>>> ui = DataType('uint')
>>> ui
<DataType.uint: 'uint'>
```

But that can be overridden (this is copied from: "3.12.0 Documentation » The Python Standard Library » Data Types » enum — Support for enumerations")

```
>>> from enum import auto
>>> class OtherStyle(Enum):
...     ALTERNATE = auto()
...     OTHER = auto()
...     SOMETHING_ELSE = auto()
...     def __repr__(self):
...         cls_name = self.__class__.__name__
...         return f'{cls_name}.{self.name}'
... 
>>> OtherStyle.ALTERNATE
OtherStyle.ALTERNATE
```

Do it right

- fastkml

In short, provide a `__repr__` that mirrors the initializer.

[end-pyhon.jpg]

And that could be the end.

That looks like a lot of ungrateful, repetitive manual labour.
[manual-labour.jpg]

but being a pythonista - I’m too lazy to spend 8 hours mindlessly performing a function, but not too lazy to spend 16 hours automating it.
[scriting-pyhon.jpg]

## crepr

It is pronounced like crêpe, the French pancake. [crepe.jpg]

A Python script that takes a module name as a command-line argument, imports the specified module, and then prints a `__repr__` method for each class defined in the module. It uses the definition found in the `__init__` method of the class.

Example here.

It is Unix-ish, it just prints the modified file to `StdOut` so you can redirect or pipe the output.
[unix-python.jpg]


It follows best practises if fully tested and type checked as a hypermodern package should be.
![hyper modern kitchen](https://github.com/cleder/talks/blob/main/hypermodern-kitchen.jpg?raw=true)

You don't have to work in an unsafe environment when you contribute to this project.
![burning kitchen](https://github.com/cleder/talks/blob/main/burning-kitchen.jpg?raw=true)

It is still in its infancy, but you can install it from PyPi
[baby-dino.jpg]

That is it,
Give your representations some love.
❤️`.__repr__(self) -> str:`
[love-repr-python.jpg]
