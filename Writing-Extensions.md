This article summarises best practises for developing an extension to Pyblish.

<br>
<br>
<br>

## Introduction

An extension, as opposed to an [[Integration|Writing Integrations]], is distinguished by providing a particular workflow in the form of plug-ins and best practices.

<br>
<br>
<br>

## Convention

An extension may contain the following.

- A README
- Documentation
- A primary Python package or module
- Plug-in(s)
- Utility modules
- Tests

And must contain a LGPLv3 license.

The README should give a brief overview of what an extension does and how to get started using it. Documentation should reside in the Wiki of a repository and may include more thorough information, such as tutorials and detailed installation instructions.

The primary Python package should contain both plug-ins and utility modules, whereas tests should reside in the root.

Utility modules may be in the form of a single module, or a thorough package. You should typically strive to make your plug-ins as nimble as possible, in the name of readability and maintenance.

In cases where an extension is a single plug-in, you don't need a primary Python package nor plug-ins directory, but can place the plug-in at the root.

In case you would like to allow for your plug-ins to be subclasses, make the `plugins` directory into a package by including an `__init__.py`.

<br>

#### Naming Convention

Any extension to Pyblish must be prefixed with `pyblish-` and it's inner Python package with `pyblish_`.

<br>

#### Directory Layout

Extensions conform to a standard Python distribution directory layout, adopted from [setuptools][layout].

```
pyblish-<extension>
├── README
├── pyblish_<extension>
│   ├── plugins
│   │   └── <plugin>.py
│   ├── <utility>.py
│   └── __init__.py
└── tests
    ├── __init__.py
    └── <test>.py
```

**Example**

```
pyblish-myextension
├── README
├── setup.py
├── pyblish_myextension
│   ├── plugins
│   │   ├── select_frogs.py
│   │   ├── validate_frogs.py
│   │   ├── extract_frogs.py
│   │   └── conform_frogs.py
│   ├── util.py
│   └── __init__.py
└── tests
    ├── __init__.py
    └── test_selectors.py
```

<br>
<br>
<br>

## Usage

An extension should be installable by either environment variables or `setup()` function.

```bash
$ PYTHONPATH=/path/to/pyblish-extension
$ PYBLISHPLUGINPATH=/path/to/pyblish-extension/pyblish_extension/plugins
```

```python
import pyblish_extension
pyblish_extension.setup()
```

[layout]: https://pythonhosted.org/an_example_pypi_project/setuptools.html#directory-structure