# Please-readme python API Part 3
You may think that the `CustomReadme` class is too vague, and the `StandardReadme` is too specific. Do not worry, here we will show you the basic steps on how to create a custom class that inherits `CustomReadme`.

First, think about what functionality you want to add. Do you want the new class to inherit the `__init__` function of the `CustomReadme` class, or do you want to add your own arguments? Do you want to add new methods? Let us figure out.

## Adding new arguments
Say you want to add another argument to your class... start out by creating a class that inherits `CustomReadme`:
```python
from pleasereadme import generate_readme

class MyCustomClass(generate_readme.CustomReadme):
    pass
```
To create custom arguments, you might want to overwrite the default `__init__` function of the CustomReadme class and create your own arguments. Alternatively, the easier way is to inherit the `__init__` function by adding the `super` function for easier functionality.

```python
class MyCustomClassOvewriteDefaultInit(generate_readme.CustomReadme):
    def __init__(self, my_own_argument):
        pass # see below how to format code here

class MyCustomClassKeepDefaultInit(generate_readme.CustomReadme):
    def __init__(self, title, description, section_1, section2):
        super().__init__(title, description, [section_1, section2])
```

***
[<- previous](Python-API-2) - [next ->]()