# The basics of the please-readme CLI
Please readme provides a command line interface that can be easily used to generate readmes. Here will be explained usage basics.

**Usage**
The keyword to run the CLI is `pleasereadme`:
```
usage: pleasereadme [-h] [-v] [-p]
```

## A little bit about the optional arguments
* **-h or --help:** open the help menu
* **-v or --version:** display the current version 
* **-p or --print** print the markdown instead of creating a readme file

## Generating a readme
To generate a readme, enter the directory you want to create it in and just type:
```
$ pleasereadme
```
You will then be greeted with this message:
```
Answer the following questions, default answers if the question is skipped will be in parentheses. To skip a question, just push the enter/return key. If no default answer is specified, the section will be left out of the readme if skipped.


The filepath of the README file (/WORKING_DIRECTORY/README.md) 
```
Here you will just answer the questions. Some questions have things in parentheses. These are the defaults: if skipped, the thing in parentheses will be rendered. However some do not have defaults. If skipped, they will just not show up on the readme. To skip a question, just type enter.

The first question is the file-path of the readme file. You can type an absolute or relative path. Just remember to add the name of the file with the md extension. If skipped, a file called `README.md` will be created in the current working directory.

***
The next question is:
```
The name of your project (MyApp)
```
This is what your project is called. For example `Random song generator` or `My first project`.

***
The next question is:
```
A paragraph describing your project
```
Just write a paragraph about what your project is about. You can add markdown syntax such as links, etc. Just be careful. Pushing enter will submit the description.

***
The following question:
```
A brief explanation of the different ways you can install the project for development purposes
```
A brief overview on the different ways to develop the project. **These should not be detailed steps, as they are addressed below** For example:
> See the instructions below on how to install. Just clone the repository and edit as needed, then submit a pull request

***
The next question is:
```
List all of the prerequisites needed to run the program. Push enter to skip/finish at any time.
Add a prerequisite - ex. Python: 
```
Basically, everything you need installed to run and develop the program, such as the programming language and third party dependencies. First write the name of the package:
```
Add a prerequisite - ex. Python: numpy
```
Then add a link to the installation of the package when it asks for the link:
```
A link to the prerequisite - ex. python.org: https://numpy.org/
```
**The cycle will repeat. Once you have written all the prerequisites or want to skip the prerequisites section, just push enter when it asks for the prerequisite**

***
After that it will ask:
```
List any steps to install the code - get the code set up on a local machine for development and testing purposes. Push enter once you have listed all the steps
An explanation for the step: (push enter to skip)
```
Now you will write a step-by-step explanation on how to install the code. Write a step, then push enter. It will then ask for code for the step:
```
Add any install code pertaining to the step (push enter if no code for this step)
```
If there is no code for this step, push enter to skip the code. The cycle will repeat. If you want to skip this section, or you are done with with the steps, push `enter` when it asks for an explanation of the step.

***
The next question is
```
Explain any tests, and what they do:
```
Just explain the different tests and what they do.

***
Then it will ask:
```
Explain how to deploy the code on a live system:
```
Write how to deploy the code on a live system. Remember you can always push enter to skip.

***
The next question is:
```
List all software/packages used to build the code - built with...
The name of the software used: 
```
For every piece of outside code used (packages, programming languages), write the name of the software, then when it asks...
```
A link to the software: 
```
...add a link to the main page of the software, and finally...
```
A short 5 letter phrase describing what the software did: 
```
Write a phrase describing the software's role in your project. For example:
> the web framework used

The loop will continue, once you have added all software, and are ready to move on, just push enter.

***
It will ask about how to contribute
```
How to contribute (read CONTRIBUTING.md) 
```
If left blank, a default message about reading CONTRIBUTING.md will be added.

***
Versioning:
```
Versioning (semver)
```
Versioning is sematic unless specified otherwise.

***
Now it will ask for an author. Here list any main contributors:
```
List any main authors that helped contribute
The name of the author:
```
It will then ask for what they did:
```
A 3 letter phrase of what they did:
```
You can write for example
> initial work

It will then ask for the username of the author, which is the github/gitlab/bitbucket/etc username of the user:
```
The username of the author:
```
And finally a link to the github/etc homepage of the user:
```
A link to the user's profile/homepage
```

***
Project license: will be MIT by default:
```
Project license (MIT): 
```

***
One last loop/question. List any hat tips, inspiration, etc. Then push enter when done:
```
Acknowledgements - hat tips, inspiration, etc.
* 
```

***
You will finally see a confirmation page. Type `y` to create the readme and `n` to cancel. That is basically it!


***
[<- previous](Python-API-3)