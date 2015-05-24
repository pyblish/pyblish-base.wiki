This article summarises best practises for developing integrations of Pyblish into hosts, such as Autodesk Maya and SideFx Houdini.

<br>
<br>
<br>

## Introduction

Pyblish is a pure-Python library, you can use it either as-is, via it's command-line or graphical user interface. An integration consists of a series of plug-ins common across integrations along with the means to run its GUI.

<br>
<br>

##### Common plug-ins

The following plug-ins must be implemented for every integrations.

|Name                         |Key              | Value           
|-----------------------------|-----------------|----------------------------
|select_current_file.py       |currentFile      | The currently opened file
|select_current_workspace.py  |currentWorkspace | (Optional) The currently opened workspace or project
|select_host_version.py       |hostVersion      | (Optional) Version of current host

<br>
<br>

##### Graphical User Interface

The user interface is designed to run as an individual process that interacts with the target host via interprocess-communication.

For that to work, a host must support being communicated with externally.


<br>
<br>
<br>

## Naming Convention

Any integration with Pyblish must be prefixed with `pyblish-` and it's inner Python package with `pyblish_`.

##### Directory Layout

Integrations conform to a standard Python distribution directory layout, adopted from [setuptools][layout].

```
pyblish-<hostname>
├── README
├── setup.py
├── pyblish_<hostname>
│   ├── plugins
│   │   └── <plugin>.py
│   └── __init__.py
└── tests
    ├── __init__.py
    └── <test>.py
```

For example.

```
pyblish-maya
├── README
├── setup.py
├── pyblish_maya
│   ├── plugins
│   │   └── select_current_file.py
│   └── __init__.py
└── tests
    ├── __init__.py
    └── test_selectors.py
```

[layout]: https://pythonhosted.org/an_example_pypi_project/setuptools.html#directory-structure