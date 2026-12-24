# Lambda functions

In Python, a lambda is a one-line function you write inline without naming it. When you only need a quick check or simple calculation, it lets you skip a full `def` block.

You'll often see lambdas used to clean up or filter data, though most developers prefer list comprehensions for basic mapping and filtering.

Custom sorting is where lambdas still hold up well. If you have a list of dictionaries and want to sort them by a nested key, you can pass a lambda to the `key` parameter of `sorted()`. That's quicker than writing a separate function just to tell Python which value to look at.

```python

# A list of dictionaries representing products
products = [
    {"name": "Laptop", "price": 1200},
    {"name": "Mouse", "price": 25},
    {"name": "Monitor", "price": 300},
    {"name": "Keyboard", "price": 75}
]

# Use a lambda as the sorting key to look at the 'price' value
sorted_products = sorted(products, key=lambda item: item["price"])

# Print the result
for product in sorted_products:
    print(product)
```

```python

# The goal: Get a list of products that cost more than $50

# Method A: Using filter() and a lambda function
# (Requires casting back to a list, which feels a bit clunky)
expensive_lambda = list(filter(lambda item: item["price"] > 50, products))

# Method B: Using a List Comprehension
# (More readable, more idiomatic Python)
expensive_comprehension = [item for item in products if item["price"] > 50]

print(expensive_comprehension)
```