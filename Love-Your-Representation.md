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

`__repr__` is like giving a very detailed and technical description of the toy. It's what we tell someone who needs to know all the nitty-gritty details about the toy. It's like saying, "This toy is made of plastic, has four wheels, and comes in different colors."
[tech-python.jpg]

Usage in the std library

Weird examples
[weird-python.jpg]