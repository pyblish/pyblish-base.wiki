Hi all,

Today I'm going to be laying forth some changes to the layout of our code in an effort to simplify and make room for our upcoming GUI development.

Here are some highlights (click to jump down).

- [Code divided between *backend* and *frontend*](#backend-versus-frontend)
- [Plugins are generators](#plugins-are-generators)
- [Good bye `domain.py`and `abstract.py`](#good-bye-domain.py-and-abstract.py)
- [Separated integration and resources](#separating-integration-and-resources)
- [Code quality statistics](#code-quality)
- [ReadTheDocs.org](#readthedocs.org)

# Backend versus Frontend

Borrowed from web-development terminology and inspired by [the limetext repo][limetext], the top-most layout looks like this

- [ ] ![folder][] publish
 - [ ] ![folder][] backend
 - [ ] ![folder][] frontend
 - [ ] ![folder][] vendor
 - [ ] ![file][] config.json
 - [ ] ![file][] config.py
 - [ ] ![file][] lib.py
 - [ ] ![file][] main.py
 - [ ] ![file][] version.py

Terminology described [here][backend], but in a nutshell, *frontend* means GUI whereas *backend* is everything we've worked on so far.

The goal is for `frontend` to have access to everything `backend`, but not the other way around. Anything outside of the two packages will be accessible from both, such as `config.py`

```python
  _________________________
 |                         |
 |        frontend         |
 |_________________________|
         ^           ^
  _______|_______    |
 |               |   |
 |    backend    |   |
 |_______________|   |
         ^           |
  _______|___________|_____
 |                         |
 |        publish          |
 |_________________________|
```

[backend]: http://en.wikipedia.org/wiki/Front_and_back_ends

# Plugin generators

Now that plugins are responsible for distinguishing between compatible instances - e.g. Only model plugins operate on model instances - we need a way of getting feedback from what is happening whilst the plugin is running.

A generator will return results from a loop before the loop as finished running, so that we may choose to act upon results, or exceptions, as they are happening.

```python
for instance, error in process('validators', context):
    print "This instance was just processed: {0}".format(instance)
    print "And it has this error (if any): {0}".format(error)
```

It does mean a more complex use, as we can't simply do this anymore:

```python
process('selectors', context)
process('validators', context)
...
```

As the result would just return a generator without it actually having done anything. For it to perform on a single instance at a time, you can use `next()`

```python
instance, error = next(process('validators', context)
```

At the end of the day, using generator will allow plugins to be responsible for choosing which instances to process and at the same time provide enough flexibility for us to get an overview of what it happening from the outside. To the implementer of each plugin, it will also mean finer control over how and where to throw exceptions, at the one-off cost of understanding the Python generators.

#### Errors are returned

Inspired by the Go programming language, exceptions are returned rather than embedded into object.

This allows us to receive exceptions without actually cancelling the process.

```python
for instance, _ in process('validators', context):
    # Errors go into "_" which is another way of saying "we don't care"
```

In other cases, we want to be aware of exceptions, so we can notify users about them, but not necessarily cancel what is going on.

```python
for instance, error in process('validators', context):
    if error is not None:
        self.notify("Something has gone wrong: {0}".format(error)
```

And finally, in some cases, failing is our best option.

```python
for instance, error in process('validators', context):
    if error is not None:
        raise error
```

# Goodbye domain.py and abstract.py

After some thought, it became clear to me that most everything in these two modules were solely concerned with plugins, so I stashed them where they belonged. 

 - [ ] ![file][] ~~abstract.py~~
 - [ ] ![file][] ~~domain.py~~
 - [ ] ![file][] plugin.py

The number of import statements went down, encapsulation went up and implementing a plugin has been reduced to merely importing `publish.plugin`.

Not  to mention getting rid of the ambiguity of the two terms "domain" and "abstract".

# Separated integration and resources

I'd like to propose keeping a *main* repo for Publish clean of host dependencies, and instead store those within separate repositories, like this:

- [ ] [publish-maya](https://github.com/abstractfactory/publish-maya)
- [ ] [publish-nuke](https://github.com/abstractfactory/publish-nuke)
- [ ] [publish-houdini](https://github.com/abstractfactory/publish-houdini)

This way, we do not only allow ourselves a clean codebase that is easier to understand and develop, especially for those without access to all of our supported hosts, but it also lets us maintain separate issues and documentation and wiki for each host, along with isolating developers only interested in particular hosts.

As this does introduce a change in the high-level interface for Publish as a whole, you must therefore:

1. Pull [publish-maya][maya]
2. Update your PYTHONPATH

Down the line, their installation would follow Publish, allowing users to only install for hosts they are interested in.

```bash
$ pip install pypublish
$ pip install pypublish-maya
```

At the end of the day, this will allow us to better focus our efforts in integrating various hosts along with keeping our main efforts isolated and independent.

### Code Quality

In addition to changes, there are some additions as well.

- [Travis-ci](#travis)
- Coveralls
- ReadTheDocs

#### Travis

[![Build Status](https://travis-ci.org/mottosso/publish.svg?branch=master)](https://travis-ci.org/mottosso/publish)

Travis is a web-service that will run upon each push to the main repository. It will run all of our tests along with installing Publish from PyPI. If it succeeds, it will highlight our "badge" and pass along coverage information to coveralls.

#### Coveralls

[![Coverage Status](https://coveralls.io/repos/mottosso/publish/badge.png?branch=master)](https://coveralls.io/r/mottosso/publish?branch=master)

[coverage.py][] is a module that checks how much of our code is being touched by our tests. E.g. if a tests runs `publish.main.publish_all`, then those lines of code will be considered *covered*. So it goes for every single line that we make.

We should strive to have tests that touch at least every part of our code. Some parts will be touched multiple times, and that is fine (it won't be considered *more covered* or anything).

[coveralls.io](https://coveralls.io/) then is another web-service that wraps this up into an automated procedure that runs every time we push to the main repo. For this, we get a shiny badge on the front page saying how much of our code is being covered in tests.

# ReadTheDocs.org

Preliminary documentation has been uploaded to ReadTheDocs.

- [publish.readthedocs.org](http://publish.readthedocs.org)

If you've wondered about the particular style with which I usually comment my code, this is the reason. The style is called [Napoleon][] is and the one I recommend using. By following this, or any, convention, ReadTheDocs, or more exactly [sphinx][] can make assumptions about our doc-strings so as to better populate the automated documentation, such as formatting arguments and return-values of methods or classes.

Like Travis and Coveralls, ReadTheDocs will also run upon each push, keeping documentation in-sync with our code.

Documentation is stored [here][docs] and looks like this:

- [ ] ![folder][] docs
 - [ ] ![file][] Makefile
 - [ ] ![file][] conf.py
 - [ ] ![file][] **index.rst**
 - [ ] ![file][] make.bat
 - [ ] ![file][] **overview.rst**
 - [ ] ![file][] **reference.rst**
 - [ ] ![file][] requirements.txt

The bold files are the complete documentation at this point. Do get acquainted with it, the style is called ReST. Markdown is unfortunately not supported, nor suitable, for the automatic generation of documentation from doc-strings, hence ReST and not Markdown.

[docs]: https://github.com/mottosso/publish/tree/master/docs
[Napoleon]: http://sphinxcontrib-napoleon.readthedocs.org/en/latest/example_google.html
[sphinx]: http://sphinx-doc.org/
[coverage.py]: http://nedbatchelder.com/code/coverage/
[maya]: https://github.com/abstractfactory/publish-maya
[limetext]: https://github.com/limetext/lime
[folder]: https://cloud.githubusercontent.com/assets/2152766/4022925/ead80d90-2b65-11e4-812c-64ce9e8be076.png
[file]: https://cloud.githubusercontent.com/assets/2152766/4022926/00cc3568-2b66-11e4-877f-375f46581d6e.png