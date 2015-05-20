This article summarises best practises for developing an extension to Pyblish.

<br>
<br>
<br>

### Introduction

An extension, as opposed to an [[Integration|Writing an Integration]], is distinguished by providing a particular workflow in the form of plug-ins and best practices.

##### Naming Convention

Any extension to Pyblish must be prefixed with `pyblish-` and it's inner Python package with `pyblish_`.

##### Directory Layout

Extensions conform to a standard Python distribution directory layout, adopted from [setuptools][layout].

```
pyblish-<extension>
├── README
├── setup.py
├── pyblish_<extension>
│   ├── plugins
│   │   └── <plugin>.py
│   └── __init__.py
└── tests
    ├── __init__.py
    └── <test>.py
```

For example.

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
│   └── __init__.py
└── tests
    ├── __init__.py
    └── test_selectors.py
```

[layout]: https://pythonhosted.org/an_example_pypi_project/setuptools.html#directory-structure