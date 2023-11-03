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

- datetime
- dataclasses
- fastkml

Weird examples
[weird-python.jpg]

- Enums
- object

Do it right

- fastkml

In short provide a `__repr__` that mirrors you initializer.

[end-pyhon.jpg]

And that could be the end, but being a pythonista - I’m too lazy to spend 8 hours mindlessly performing a function, but not too lazy to spend 16 hours automating it.
[scriting-pyhon.jpg]

Enter crepr

It is pronounced like crêpe, the French pancake. [inmage?]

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
