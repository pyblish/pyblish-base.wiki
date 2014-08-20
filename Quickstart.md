Hi,

On this page, I'll try and summarise how things are laid out within this GitHub repository so as to make you comfortable in both using and contributing to the project. To start out, let's have a look at the very first thing you see when landing on the main repository page.

> Keep in mind that the best way to learn is to try it out for yourself. That is why the master branch of this repository is always kept working; do clone yourself a copy and run the associated examples. Most notably, [`multiple_selection`][demo] for Autodesk Maya.

[demo]: https://github.com/abstractfactory/publish/blob/83a4d729ff090e8e9d4922400637f0e78d558196/resources/tests/selection/multiple_selection_test/maya/scenes/v001.ma

## The Repository

The very first thing you encounter when heading to the main [repository page][repo] is this:

- [ ] [[/images/octicon-file-directory.png]] [`publish`][]
- [ ] [[/images/octicon-file-directory.png]] [`resources`][]
- [ ] [[/images/octicon-file.png]] [`.coveragerc`][]
- [ ] [[/images/octicon-file.png]] [`.gitignore`][]
- [ ] [[/images/octicon-file.png]] [`.travis.yml`][]
- [ ] [[/images/octicon-file.png]] [`CONTRIBUTORS.txt`][]
- [ ] [[/images/octicon-file.png]] [`LICENSE.txt`][]
- [ ] [[/images/octicon-file.png]] [`README.md`][]
- [ ] [[/images/octicon-file.png]] [`README.txt`][]
- [ ] [[/images/octicon-file.png]] [`setup.py`][]

[`publish`]: https://github.com/abstractfactory/publish/tree/master/publish
[`resources`]: https://github.com/abstractfactory/publish/tree/master/resources
[`.coveragerc`]: https://github.com/abstractfactory/publish/tree/master/.coverage
[`.gitignore`]: https://github.com/abstractfactory/publish/tree/master/.gitignore
[`.travis.yml`]: https://github.com/abstractfactory/publish/tree/master/.travis.yml
[`CONTRIBUTORS.txt`]: https://github.com/abstractfactory/publish/tree/master/CONTRIBUTORS.txt
[`LICENSE.txt`]: https://github.com/abstractfactory/publish/tree/master/LICENSE.txt
[`README.md`]: https://github.com/abstractfactory/publish/tree/master/README.md
[`README.txt`]: https://github.com/abstractfactory/publish/tree/master/README.txt
[`setup.py`]: https://github.com/abstractfactory/publish/tree/master/setup.py
[repo]: https://github.com/abstractfactory/publish

Starting from the top, we've got [`publish`][]. This is the main Python package, the one in which all Python source code is hosted. Everything else is pretty much just sugar for GitHub. Let's cover some of those before moving on.

[`resources`][] contains files which we'll use during development. Primarily, pre-packages scene files that one could open up with the current version of Publish and simply hit "publish". The scene, if set-up correctly, should publish itself. The idea is to allow others to study these to get an understanding of how things work on a more practical level.

The remaining files are less necessary, except perhaps for [`CONTRIBUTORS.txt`][] for which I introduce you to append yourself if you haven't already been included! As for the rest, let's not worry about those and instead have a look at the main event.

## The Package

Within the [`publish`][] subdirectory, there are a number of modules relevant to your learning experience.

- [ ] [[/images/octicon-file-directory.png]] [`integration`][]
- [ ] [[/images/octicon-file-directory.png]] [`mock`][]
- [ ] [[/images/octicon-file-directory.png]] [`tests`][]
- [ ] [[/images/octicon-file-directory.png]] [`plugins`][]
- [ ] [[/images/octicon-file-directory.png]] [`vendor`][]
- [ ] [[/images/octicon-file.png]] [`__init__.py`][]
- [ ] [[/images/octicon-file.png]] [`abstract.py`][]
- [ ] [[/images/octicon-file.png]] [`domain.py`][]
- [ ] [[/images/octicon-file.png]] [`config.json`][]
- [ ] [[/images/octicon-file.png]] [`config.py`][]
- [ ] [[/images/octicon-file.png]] [`main.py`][]
- [ ] [[/images/octicon-file.png]] [`plugin.py`][]
- [ ] [[/images/octicon-file.png]] [`version.py`][]


> You may wonder why the Python package is separated into a duplicate directory within the main repo. Well, the reason for this is for clear separation between what is source code, and what is not. It is mere coincidence that both the repo and Python package is called "publish" as both the repo and package could easily be called something else.

The first thing you'll want to pay attention to, is [`main.py`][]. 

### [[/images/octicon-file.png]] [`main.py`][]

This is, as the name implies, the main entry point of Publish and is where all other modules come together. Once we've got a graphical user interface going, this is where this user interface will get initiated and shown, but for now, it merely bind together all pieces and perform the simplest of publishes via the function: [`publish_all()`][]

Go on, have a look at it, it's very short.

The function illustrates the complete process of Publish; starting from Selection, to Validation, Extraction and ending with Conform.

- See also **[Process](process)**

### [[/images/octicon-file.png]] [`domain.py`][]

The name "domain" in this context merely means "specific" and represents the highest-level, aside from an API, implementations of Publish. As an example, in an asset management system, `Entity` may be the super-class of `Shot` and `Sequence`. `Shot` and `Sequence` are domain objects, in the feature film domain and applies mainly to feature film or anything with shots and sequences. `Level` however is associated with the games, as opposed to the film domain. Yet they both inherit from `Entity`.

We'll pin-point the meaning of it as we go and I'll (or you'll!) try and keep this wiki as accurate and current as possible.

### [[/images/octicon-file.png]] [`config.py`][]

Surrounding this module are a number of utility modules.

- [ ] [[/images/octicon-file.png]] [`config.json`][]
- [ ] [[/images/octicon-file.png]] [`config.py`][]

`config.json` contains a small number of configurable variables that are used within Publish. Such as how to distinguish between publishable sets within hosts and what to call the folder under which published material is stored.

Go on, [have a look inside][config.json].

You'll also notice the equivalent [`config.py`][] file beside it; what's that all about? Well, as it turns out, dealing with JSON directly isn't as convenient as it could be and, quite frankly, produces less readable code. So [`config.py`][] is merely wrapping this JSON file into a Python module, so as to make accessing it as transparent as accessing any other module across the package.

```python
# E.g. instead of this:
>>> import os
>>> import json
>>> import publish
>>> path_to_json = os.path.join(os.path.dirname(publish.__file__), 'config.json')
>>> with open(path_to_json, 'r') as f:
...     config = json.load(f)
>>> prefix = config.get('prefix')

# We can can do:
>>> import publish.config
>>> prefix = publish.config.prefix
```

Cleaner, no?

### [[/images/octicon-file.png]] [`plugin.py`][]

- [ ] [[/images/octicon-file.png]] [`abstract.py`][]
- [ ] [[/images/octicon-file.png]] [`plugin.py`][]

These are likely the most techie modules you'll encounter. You'll get along fine not understanding them, but if you're interested in contributing to the project I would recommend spending a few minutes trying to grasp how and where they are used.

[`plugin.py`][] is rather self-contained and comes with an `if main ==` clause at the end to allow you to test it out in isolation. If you simply run the module, you'll see a number of plugins get printed in your console. These are plugins discovered by this module and plugins used by the rest of Publish.

[`abstract.py`][] contains the interfaces, or abstract base-classes of common objects throughout Publish. Most notably, the interface with which plugins are implemented. They're quite simple and hopefully not too scary; boasting a single method (e.g. `process()`) and a few attributes (e.g. `__families__`)

### [[/images/octicon-file-directory.png]] [`integration`][]

The first of subdirectories concern integration with other hosts, most notably Autodesk Maya. It is within this folder that each host-specific implementation reside and should, if done correctly, be the only modules with any dependence on any host.

### [[/images/octicon-file-directory.png]] [`tests`][]

If you haven't worked much with tests before, don't fret, they are here to help.

- [ ] [[/images/octicon-file-directory.png]] [`mock`][]
- [ ] [[/images/octicon-file-directory.png]] [`tests`][]

The [`tests`][] package contains a number of tests (that should each run successfully) designed to capture a specific behavioural aspect of Publish. By having these around, and ensuring that they always completes successfully, you can feel confident in contributing to the project without introducing change or breakage in other parts of the code that you may not have touched.

### [[/images/octicon-file-directory.png]] [`plugins`][]

This is the big one. As the name implies, this package contains the plug-ins of Publish. Publish is, as of late, heavily plug-in based and thus most of its functionality resides in here; including how to validate instances and ultimately extract them from each host.

Open one up, I'm sure each of them will feel quite familiar and not too scary as most contain Maya-specific implementations at this point.

### [[/images/octicon-file-directory.png]] [`vendor`][]

Finally, "vendor" is just another word for "packages that are included but not developer for this project". The only one included, by the time of this writing, is [`nose`][nose] which is used for running tests.

[nose]: http://nose.readthedocs.org/en/latest/testing.html
[config.json]: https://github.com/abstractfactory/publish/blob/master/publish/config.json
[`main.py`]: https://github.com/abstractfactory/publish/blob/master/publish/main.py
[`publish_all()`]: https://github.com/abstractfactory/publish/blob/83a4d729ff090e8e9d4922400637f0e78d558196/publish/main.py#L228

[`integration`]: https://github.com/abstractfactory/publish/tree/master/publish/integration
[`mock`]: https://github.com/abstractfactory/publish/tree/master/publish/mock
[`tests`]: https://github.com/abstractfactory/publish/tree/master/publish/tests
[`plugins`]: https://github.com/abstractfactory/publish/tree/master/publish/plugins
[`vendor`]: https://github.com/abstractfactory/publish/tree/master/publish/vendor
[`__init__.py`]: https://github.com/abstractfactory/publish/tree/master/publish/__init__.py
[`abstract.py`]: https://github.com/abstractfactory/publish/tree/master/publish/abstract.py
[`domain.py`]: https://github.com/abstractfactory/publish/tree/master/publish/domain.py
[`config.json`]: https://github.com/abstractfactory/publish/tree/master/publish/config.json
[`config.py`]: https://github.com/abstractfactory/publish/tree/master/publish/config.py
[`main.py`]: https://github.com/abstractfactory/publish/tree/master/publish/main.py
[`plugin.py`]: https://github.com/abstractfactory/publish/tree/master/publish/plugin.py
[`version.py`]: https://github.com/abstractfactory/publish/tree/master/publish/version.py