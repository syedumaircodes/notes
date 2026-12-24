# Errors and Exceptions

We all write bugs. No matter how clean your code is, users will eventually find a way to break it by feeding it something you didn't anticipate. In Python, an unhandled crash will kill your entire program on the spot. Exception handling is how you plan for those inevitable trainwrecks so your script can report the problem, clean up after itself, and keep running.

Python handles exceptions with four basic blocks: `try`, `except`, `else`, and `finally`. You put the risky code inside `try`. If something goes wrong, Python stops there and jumps straight to `except` to handle the damage. If everything goes smoothly, it runs `else` instead. The `finally` block runs no matter what, whether your code succeeded, failed, or threw a massive fit.

Instead of catching everything with a generic `except:`, you can target specific exceptions. You can catch a `TypeError` when adding a string to a number, or an `OSError` when writing to a read-only file. Chaining multiple `except` blocks lets you handle each issue in its own way, and you can still put a generic `except:` at the end to catch anything you missed.

## Validating input with loops

A common use is asking users for input and making sure they give you what you asked for. Wrapping a `while True` loop around your exception handling lets you keep prompting them for an integer until they type one in.

If they type a word instead of a number, the conversion fails, the `except` block prints a warning, and the loop keeps spinning. Once they actually enter a number, the `else` block runs, prints a confirmation, and breaks out of the loop.

Just be careful if you throw a `finally` block into a loop with a `break` or `continue`. Because `finally` runs unconditionally, it executes on every loop iteration, even on the turn where the loop breaks and exits.
