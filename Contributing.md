This page describes how to start contributing to Pyblish.

<br>
<br>
<br>

## Introduction

This project is being written in Python and as such follows the [PEP08][] and Google doc-string conventions; [Napoleon][Napoleon]. It is recommended to work with a linter such as [pyflakes][].

- [Anaconda](https://github.com/DamnWidget/anaconda)
- [pyflakes][]
- [PEP08][]
- [Napoleon][]

[pyflakes]: https://pypi.python.org/pypi/pyflakes
[Napoleon]: http://sphinxcontrib-napoleon.readthedocs.org/en/latest/example_google.html
[PEP08]: http://legacy.python.org/dev/peps/pep-0008/

Contributions are made by forking the repository and submitting a pull-request.

- [Working with pull-requests](https://help.github.com/articles/using-pull-requests)
- [Checking out pull-requests](https://help.github.com/articles/checking-out-pull-requests-locally)
- [Forking workflow](https://www.atlassian.com/git/workflows#!workflow-forking)

Communication is typically centralised in Issues, where Markdown is the main method used for formatting.

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

### How can I get involved?

Read through [the guide][] to familiarise yourself with Pyblish. Then head over into [the issues][] to get a sense of how we communicate as a group, and to look for things you could potentially pick up and have a look at implementing.

- [The Guide][the guide]
- [The Issues][the issues]

[the issues]: https://github.com/abstractfactory/pyblish/issues
[the guide]: http://pyblish.com

For direct contact, send an email to marcus@abstractfactory.io. Otherwise, you are welcome to submit issues or pull-requests with your contributions.

As a side-note, the following book is very helpful in getting started with open source software and goes through some social conventions on how to communicate effectively and what we can reasonably expect from each other.

[[[/images/producingoss.gif]]][producingoss]

- See also [Producing OSS][producingoss]

[producingoss]: http://producingoss.com/

### Practices

As Pyblish develops, we're gradually transitioning into a Test-Driven Development (TDD) style, which may be familiar to most. For new features however it is best to start out with a Documentation-Driven Development style, also known as README-Driven Development.

Do take a moment to read up on those concepts, if you aren't familiar with those already. In a nutshell, it means we'll document features before writing any code, and write tests before writing any implementation.

### UML

If you are looking to draw UML, it is recommended that you use [UMLet](http://www.umlet.com/).

[TDD]: http://en.wikipedia.org/wiki/Test-driven_development
[DDD]: http://en.wikipedia.org/wiki/Domain-driven_design
[Agile Development]: http://en.wikipedia.org/wiki/Agile_software_development

### File Convention

Below are some file naming conventions used for Pyblish and any related packages.

- Snake-case for all filenames. 
  > Good: `my_file.py`<br>
  Bad: `myFile`<br>
  Bad: `Myfile_name`.py

- `util.py` is used for publicly facing convenience functions/classes.
- `lib.py` is the internal equivalent; only used by the package itself
