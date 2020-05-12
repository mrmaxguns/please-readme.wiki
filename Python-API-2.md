# Please-readme python API Part 1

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
