# Object Oriented Programming

Object-oriented programming, or OOP, lets you build custom objects that carry their own data (attributes) and actions (methods). When a project grows, writing naked functions gets hard to manage, so OOP bundles data and behavior together. You already use objects like this when you call `.append()` or `.sort()` on a list.

The main building block of OOP is a class, declared with the `class` keyword. Think of a class as a blueprint and each object you create as a house built from it. In Python, class names use CamelCase (like `MyClass` instead of `my_class`) to stand apart from lowercase functions and variables. Inside a class, a special function called `__init__` sets up the starting data for each new object. Both `__init__` and any other methods in the class need `self` as their first parameter so Python knows which object instance it's working on.

## Object attributes and state

Attributes are the variables that belong to an object. When you create a new instance of a class, `__init__` runs automatically and attaches those attributes to the object using `self`.

A `Dog` class might store strings for its breed and name, plus a boolean for whether it has spots. Most attributes differ between individual objects, though some stay the same for every instance of a class. Those are called class object attributes, and you define them at the top of the class, outside `__init__`.

## Object methods

Methods are functions written inside a class that perform actions. They let you write code that works with the object's own attributes.

A `Dog` class can have a `.bark()` method that prints a message including the dog's name. Using `self.name` inside the method tells Python which dog is barking. That access to internal data is what separates a method from a standalone function.

You can tell an attribute and a method apart by how you call them. Attributes are static properties, so you leave off the parentheses (`my_dog.name`). Methods are actions, so they need parentheses to run (`my_dog.bark()`). If you forget the parentheses, Python won't run the code. It just shows you the memory address where the method is stored. Methods can also take outside arguments, just like regular functions.

## Inheritance and polymorphism

Inheritance lets a new class (the child or derived class) take on the methods and attributes of an existing one (the parent or base class). That saves you from copying and pasting the same code across similar objects. The child class can use the parent's methods, add new ones of its own, or override any parent method by defining a new function with the same name.

Polymorphism is when different classes share the same method name but do different things. That's useful because a single loop or function can interact with different kinds of objects in the same way.

To make this work reliably, developers often use abstract classes. An abstract class is a template you aren't meant to create directly. It defines empty methods that raise `NotImplementedError`, so any child class has to write its own version.

## Special and dunder methods

Python uses special methods, often called magic or dunder (double underscore) methods, to make custom objects work with built-in functions.

Normally, if you pass a custom object to `print()`, `len()`, or the `del` keyword, Python either throws an error or outputs an ugly memory location string. Dunder methods let you define how your objects respond to those standard Python tools.

The `__str__` method returns a readable string representation of your object, which runs when someone prints it or converts it to a string. With `__len__`, you can support the built-in `len()` function by returning an integer, like the page count of a book object. You can also write `__del__` to run custom code, such as printing a quick log message, whenever you delete an object from memory with `del`. With these methods in place, your custom classes work like built-in Python objects.
