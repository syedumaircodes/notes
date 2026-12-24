
# Function parameters and arguments

People often use parameters and arguments interchangeably, but they refer to different things. Parameters are the variable names listed in a function's signature. Arguments are the values you pass in when you call the function. When Python runs the function, it binds each argument to its parameter name as a local variable and discards it once the function finishes.

Positional arguments depend on order. If a function expects `(width, height)` and you pass `(1080, 1920)` instead of `(1920, 1080)`, Python won't raise an error. It will run with the swapped values.

Keyword arguments avoid that mistake by naming the inputs: `width=1920, height=1080`. Order no longer matters, and the call is easier to read. The tradeoff is that renaming a parameter in the function means updating every call that uses its name. Positional arguments work well when a function takes two or three obvious inputs; keyword arguments help as the parameter list grows.

You can mix both styles in one call, as long as positional arguments come first. You can also make parameters optional by giving them default values, which Python uses whenever the caller omits them.

When a function needs to accept an unknown number of inputs, use `*args` and `**kwargs`. A single asterisk (`*args`) collects extra positional arguments into a tuple for handling a variable number of similar items. A double asterisk (`**kwargs`) puts extra keyword arguments into a dictionary, which works well for passing dynamic configurations or settings.

```Python
# 'width' and 'height' are PARAMETERS (the empty slots)
def calculate_area(width, height):
    return width * height

# 1920 and 1080 are ARGUMENTS (the actual data thrown into the slots)
result = calculate_area(1920, 1080)
```

```python
# Function with a default value making 'units' optional
def create_window(width, height, units="pixels"):
    print(f"Creating window: {width}x{height} {units}")

# ---- Positional Arguments (Fragile!) ----
# If you meant width=1920, height=1080, this is a silent bug:
create_window(1080, 1920)
# Output: Creating window: 1080x1920 pixels

# ---- Keyword Arguments (Self-Documenting) ----
# Order doesn't matter anymore
create_window(height=1080, width=1920)
# Output: Creating window: 1920x1080 pixels

# ---- Mixing them + Using Defaults ----
# Rule: Positional arguments MUST come first!
create_window(1920, 1080, units="inches")
# Output: Creating window: 1920x1080 inches
```