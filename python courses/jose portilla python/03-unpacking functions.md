# Unpacking Functions

Python functions can return multiple values at once as a tuple, which you can then unpack. It works the same way as separating a stock ticker from its price when iterating through a list of stock data.

Take a function that finds the employee of the month by scanning a list of employee names and their hours. It uses placeholder variables to track the highest hours seen so far and updates them as it loops through the list whenever someone has more. At the end, it returns a tuple with the winner's name and total hours.

When you call this function, you can assign the returned tuple directly to multiple variables at once. The name and hours end up in separate variables with no extra steps.

If you try to unpack more variables than the function actually returns, Python will throw a "not enough values to unpack" error. This often happens with library functions when you guess the output format wrong. If you're not sure what a function returns, save the output to a single variable first, print it to see what's inside, and then set up your variables to unpack it.
