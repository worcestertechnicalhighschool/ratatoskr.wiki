# Coding Standards

kinda rough, should make more effort in writing this.
todo: discuss with damian

## Obvious Stuff

- 4 space tabs
- Otherwise, try to follow the style of the standard library of the language you are using (i.e. snake_case naming for Python, camelCase naming for JavaScript)

## General Guidelines

- Keep things flat. Try to not deeply nest if statements.
  - A protip for avoiding deeply nested if statements is to put immediate return conditions first
- Use filter, map, and reduce when manipulating collection data. Filter and map can be done through a [list comprehension](https://www.w3schools.com/python/python_lists_comprehension.asp). Reduce can be done through a function in the [functools](https://docs.python.org/3/library/functools.html#functools.reduce) library. If you are unfamiliar with these concepts, try to learn them.
- Try to document features if you can.
- When writing comments, don't state the obvious. Try to explain why your code is there.
```python
# Don't ❌
# If x is less than 0
if x < 0:
    ...

# Do ✔
# Only accept negative numbers. Positive numbers will break the algorithm in this way...
if x < 0:
    ...
```
- When styling a component, see if there is a Bootstrap class you can override or mixin.


## Handling User Data

User data sent to the server has to be validated by a [Form](https://docs.djangoproject.com/en/4.0/ref/forms/) model.