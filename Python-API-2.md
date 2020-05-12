# Please-readme python API Part 2

## The StandardReadme class
Now you may be thinking that all of this is awfully complex. Well, it is just meant so that you have more control and flexibility over templates. If this is not for you, then we have another option. The `StandardReadme` class. This class inherits the methods of `CustomReadme` but provides a more structured format to create readmes. Let us look at the syntax:
```python
StandardReadme(
    title=None,
    description=None,
    getting_started=None,
    running_tests=None,
    deployment=None,
    built_with=None,
    contributing=None,
    versioning=None,
    authors=None,
    license=None,
    acknowledgements=None,
)
```
It probably looks like a lot. However, now a more structured group of sections is used.

**Arguments**
* `title` - same as before, the title on the top of the markdown following a `#`
* `description` - right under the title, text describing the project
* `getting_started` - information on how to install the code for testing and development purposes
* `running_tests` - a description of the tests and how to perform them
* `deployment` - how to deploy the project on a live system
* `built_with` - a list of software that was used to create the code
* `contributing` - how to contribute
* `versioning` - the versioning scheme
* `authors` - main contributors to the project
* `license` - the project license
* `acknowledgements` - hat tips, thank you's, inspiration, etc.

Each of the arguments is a tuple in the form of:
```
(
    "Title of the section (ex: running the tests)",
    [
        ("id number (ex: 0)", ["data type (ex: code)", "data"])
    ]
)
```
Looks familiar if you read part 1. As you can see, this class just breaks the readme down into chunks. Neat!

## Things To Know About The StandardReadme class
* The format of the markdown syntax and sections is exactly the same as in `CustomReadme`.
* Arguments left blank will not show up on the readme
* **All the methods of the StandardReadme class are exactly the same as methods of the `CustomReadme` class**.

***
[<- previous](Python-API-1) - [next ->](Python-API-3)