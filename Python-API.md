# Please-readme python API
Please-readme is based on README classes which are like README templates. These classes have README creation functions. To import these classes and the basic functionality, see below:
```python
from pleasereadme import generate_readme
```

## The CustomReadme class
The `CustomReadme` class is the most flexible and basic class that all other classes in this module inherit. It provides the least amount of restrictions for creating READMEs. Let's take a look at the syntax:
```python
CustomReadme(title=None, description=None, sections=None)
```
**Arguments**
* title (str): the title of the readme (the first line in the readme)
* description (str): a description right under the title of the readme that describes the project.
* sections (list): a list of tuples (see below for `section notation`)

### Title
The title argument will render like this:
```
1| # The title goes here
```

### Description
The description will render under the title:
```
1| # The title goes here
2| The description goes here
```

### The sections render under the description:
```
1| # The title goes here
2| The description goes here
3| Sections go here and farther down...
```

### Sections
The sections parameter takes in a special type of object as shown below:
```python
[ # A list of tuples
    ( # Each tuple is a separate section
        "The name of the section (str) ex: Installation",
        [
            ("unique id number (str) ex:0", ["content type (str) ex:ul", "data the type depends"])
        ]
    ),
    (
        "Another section",
        ...
]