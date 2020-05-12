# Please-readme python API Part 1
Please-readme is based on README classes which are like README templates. These classes have README creation functions. To import these classes and the basic functionality, see below:
```python
from pleasereadme import generate_readme
```

## Table of contents
* [The CustomReadme class](#The-CustomReadme-class)
    * [Title](#Title)
    * [Description](#Description)
    * [Sections](#Sections)
    * [Things to know about sections](#Things-to-know-about-sections)
    * [Markdown data types](#All-markdown-data-types)
* [Methods of CustomReadme](#Methods-of-CustomReadme)
    * [generate_template method](#generate_template)
    * [create method](#create)



## The CustomReadme class
The `CustomReadme` class is the most flexible and basic class that all other classes in this module inherit. It provides the least amount of restrictions for creating READMEs. Let's take a look at the syntax:
```python
CustomReadme(title=None, description=None, sections=None)
```
**Arguments**
* `title` (str): the title of the readme (the first line in the readme)
* `description` (str): a description right under the title of the readme that describes the project.
* `sections` (list): a list of tuples (see below for `section data type`)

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

### The sections render under the description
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
    )
]
```

Let us understand... Why do we use lists of tuples, not dictionaries. Well, because dictionaries are inherently not ordered which is a problem when we are writing a README. You wouldn't want installation steps mixed up! Now onto each part:
* The outer list contains tuples, each tuple represents a section in the README.
* The first index in the tuple is the name of the section. Section names render as `## NAME`.
* The second index is another list of tuples. This is the content of the section. Each tuple is a section within the section (subsection). There can be as many subsections as you want.
* The first index is a unique id number (the standard is counting up from zero for every subsection.). There can be the same id numbers in different sections. The id number is so that each element in the ordered dictionary is unique and you can't accidentally overwrite something.
* The second index is a list. The first index in the list is the data type (aka. markdown data type) such as title (`###`), sub-title (`####`), code (` `` `), ul (unordered list: `*`), etc. (see: [all data types]()). The rest of the indices in the list depend on the data type you chose.
* Remember, that this is markdown, so you can make your data include markdown links, etc.

**Now for some practice**

For example, the following section object...
```python
[
    (
        "Benefits of programming",
        [
            ("0", ["text", "Here are some benefits of programming:"]
            ("1", ["ul", ["Self courage", "Enjoyment", "Improved intelligence"]])
            ("2", ["blockquote", "Coding is a great hobby"])
            ("3", ["text", "for more info visit [this link](example.com)"]
        ]
    )
]
```
would render as this:
```
## Benefits of programming
Here are some benefits of programming:
* Self courage
* Enjoyment
* Improved intelligence
> Coding is a great hobby
for more info visit [this link](example.com)
```

### Things to know about sections
* If an any one of the sections looks like this:
    ```
    ("section name", "")
    ```
   ... the section will not render in the markdown
* All data can use markdown links, etc:
    ```
    ("section name", [("0", ["text", "Example: [link](example.com), **bold**, *italic*, etc"])])
    ```
   the section above will render as markdown.

### All markdown data types
* `title`:

    **Syntax**
    `["title", "thing you want in the title"]` will look like:
    `### thing you want in the title`

* `sub-title`:

    **Syntax**
    `["sub-title", "thing you want in the subtitle"]` will look like:
    `### thing you want in the subtitle`

* `code`:

    **Syntax**
    `["code", "the line of code"]` will look like:
    `` `the line of code` ``

* `multi-line-code`:

    **Syntax**
    `["multi-line-code, ["first line", "second line"], "programming language"]` will look like:
    ````
    ```programming language
    first line
    second line
    ```
    ````

* `text`:

    **Syntax**
    `["text", "the text"]` will look like:
    `the text`

* `blockquote`:

    **Syntax**
    `["blockquote", "quote"]` will look like:
    `> quote`

* `multi-line-blockquote`:

    **Syntax**
    `["multi-line-blockquote", ["line 1", "line 2"]]` will look like
    ```
    > line 1
    > line 2
    ```

* `hr`

    **syntax**
    `["hr"]` will look like
    `***`

* `ul`

    **syntax**
    `["ul", ["element 1", "element 2"]]` will look like
    ```
    * element 1
    * element 2
    ```

* `ol`

    **syntax**
    `["ol", ["number 1", "number 2"]]` will look like
    ```
    1. number 1
    2. number 2
    ```

## Methods of CustomReadme
So you passed in the arguments during the creation of this class, as you see above, different inputs produce different outputs. But how do you get those outputs? The answer is CustomReadme methods.

### generate_template
The first method returns a string that contains valid markdown. Lines start with newlines.

**Syntax**
```python
generate_template()
```

**Example**
```python
data = [
    (
        "Example",
        [
            ("0", ["text", "blah blah blah"]),
            ("1", ["code", "some code"])
        ]
    )
]

my_template = generate_readme.CustomReadme("One Example", "Description", data)

my_template.generate_template()
```
would return...
```
'# One Example\nDescription\n\n## Example\nblah blah blah\n```some code```'
```

### create
The second method not only returns the template, it also creates a markdown file with all the template data in the specified filepath.

**Syntax**
```python
create(path=None)
```
Arguments:
* path: the absolute or relative path of the markdown file. If left as none, it will generate a file called `README.md` in the current working directory.

**Example**
Building from the previous example, say we are in the directory `/home/me/stuff`...
```
my_template.create()
```
would create a `README.md` in `/home/me/stuff`:
README.md:
````
# One Example
Description

## Example
blah blah blah
```some code```
````

***
[<- previous](https://github.com/mrmaxguns/please-readme/wiki) - [next ->](Python-API-2)