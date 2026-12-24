# Copying lists

Running experiments or testing logic directly on raw data causes headaches, and copying in Python has a few traps. Depending on how you do it, you either get a real duplicate or another name pointing to the exact same data.

## Equality doesn't mean copying

The equals operator (`=`) doesn't copy a list. It creates a new label pointing to the existing list in memory. If you write `b = a` and modify `b`, `a` changes too because both names refer to the exact same object. Don't use `=` if you need to change one list without breaking the other.

## Shallow copies

Calling the built-in `.copy()` method creates a new list in memory, so adding or removing items leaves the original untouched.

The catch is that `.copy()` only duplicates the outer container. If your list contains nested items, like a list of lists or a list of dictionaries, those inner items are still shared between both lists. Changing a value inside a nested item shows up in both places.

## Deep copies

When you need nested structures to stay completely separate, import the `copy` module and call `copy.deepcopy()`. It duplicates everything recursively, from the top-level list down to every nested value. That takes more time and memory, but the new data structure is completely independent of the original.