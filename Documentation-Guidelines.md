# What needs to be documented

Every module that we write code in. This includes ratatoskr.app.models and other modules like that.
Every class should have it's own page.
We should also document our templates too. Each template path should have it's own documentation path, for instance 'app/layouts'.

# Naming each page

Each page should be named after the module, for example:

- ratatoskr.app.views
- ratatoskr.app.models
- ratatoskr.app.management.commands

Each class should be in it's own page, name like:

- ratatoskr.app.models.Schedule

Template paths use backslash, as we can't use forward slash for our page names:

- app\layouts\base.html

Management commands should be named like:

- Command commandname

Inclusion tags should be named like:

- Component component_name

# What to document:

- Classes (and it's methods and properties)
- Functions
- Layout Templates

# Guidelines

- Write

# Example of function documentation:

## add(a: int, b: int) -> int

Returns the sum of a and b 

# Example of class documentation

# class Animal

Describes an animal or something idk

## Properties

- name: string
- age: float
- sound: string

## Methods

## Animal.make_sound() -> None

Makes the animal make a sound

# Example of Layout Template documentation

# app/layouts/base.html

## block head

Additional content in head

## block body

Body content

