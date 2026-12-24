# String Interpolation

String formatting or string interpolation is just a fancy way of saying sticking a variable inside a string. While you can use basic concatenation with the plus sign to combine text and variables, it gets messy when you have more than one or two values. Python has two main tools for this, the `.format()` method and formatted string literals known as `f-strings`.

## The format method

The `.format()` method uses curly braces as placeholders inside your string. When you run the code, Python replaces those braces with whatever you pass into the `.format()` call at the end. You can let the variables drop in order, use index numbers to swap the order or repeat a word, or assign keywords to make the placeholders look like actual variables.

The method also has a specific syntax for formatting decimals. By using {value:width.precisionf}, you can control the spacing and decimal places of a floating-point numbers.

## Formatted string literals (f-strings)

Python 3.6 added f-strings, which cut out the extra method call at the end of the string. If you put an f right before your opening quotation mark, you can write your variable names directly inside the curly braces.
