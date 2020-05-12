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
To create custom arguments, the easiest way is to inherit the custom readme class and keep the `__init__`, then format the arguments into a list and pass them as the sections. If you want to add more functionality such as new methods, you may want to create your own `__init__`. If you choose to do so, make sure to set `self.title` to the title, `self.description` to the description and set `self.sections` to the sections object.

Most simple way to structure custom readme classes:
```python
class MyCustomClassKeepDefaultInit(generate_readme.CustomReadme):
    def __init__(self, title, description, section_1, section2):
        super().__init__(title, description, [section_1, section2])
```
***
[<- previous](Python-API-2) - [next ->](Command-Line-Interface-Basics)