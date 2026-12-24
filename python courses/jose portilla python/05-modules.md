# Modules and Packages

A module is just a single Python file. When you write code in one script and pull it into another with an import statement, you're using a module. Breaking code apart like this stops your files from turning into unreadable, thousand-line walls of text. It lets you tuck helper functions away in their own files where they belong.

As your project grows, you'll want to group those modules into folders. That's what a package is: a folder containing a collection of modules. To make Python treat a standard directory as a package, drop an empty file called `__init__.py` inside it. Without that file, Python won't recognize the folder when you try to run imports. If you nest folders deeper to create sub-packages, every subfolder needs its own `__init__.py` file too.

To import modules nested deep inside a package, chain the names together with dots. For instance, `from MyMainPackage.SubPackage import mysubscript` tells Python where to look. Once it's imported, you can call any function inside that script without cluttering your main workspace.

## How `__name__` and `"__main__"` work

When you run a script from your terminal, Python starts at the top and runs everything at indentation level zero. Unlike C++ or Java, Python has no default "main" entry function that fires up automatically. It just reads the file top to bottom, defining functions and running any global code it finds along the way.

To give you some control over this, Python sets a built-in variable called `__name__` to `"__main__"` when you run a file directly. That's why developers use `if __name__ == "__main__":`. If you put your main execution logic under that check, it only runs when you execute the file itself. If another program imports your script to borrow a specific function, the main logic is skipped. It's a simple trick that lets a single Python file act as both a runnable script and a reusable library.
