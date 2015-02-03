This guide will take you through the installation of Pyblish on a networked location, in which each computer has access to the same Pyblish libraries.

## Installing the libraries

A vanilla `pip install` is best for learning about and testing Pyblish in a closed, personal environment, as it will install it locally into the system-wide repository of Python packages.

In this case however, we have two variables that differ.

- We'll need to have access to Pyblish from within Maya
- We'd like to have access to Pyblish from a network location.

Thus it is recommended to pull directly from source so as to reap the benefits of bleeding-edge updates.

**Cloning the libraries from a terminal**

1. Launch a terminal
2. Type this in

  ```bash
$ mkdir github  # Or whichever parent directory you prefer
$ cd github
$ git clone https://github.com/abstractfactory/pyblish.git
$ git clone https://github.com/abstractfactory/pyblish-maya.git
$ git clone https://github.com/pyblish/pyblish-endpoint.git
$ git clone https://github.com/pyblish/pyblish-qml.git
$ git clone https://github.com/pyqt/python-qt5.git
```

## Exposing Python to Maya

In order to make Maya aware of Pyblish, we have a number of options.

1. Modify system-wide `PYTHONPATH` prior to launch
2. Modify local `PYTHONPATH` prior to launch
3. Append to `sys.path` from within the application

(1) might not be feasable for you and (2) requires your users to either manually modify `PYTHONPATH` themselves before running Maya, or that they have access to a script that does it for them.

(3) on the other hand works in any environment as it only ever affects one particular running instance of an application.

**Append the repositories to your `sys.path`**

1. Launch the Maya Script Editor
2. Run this*
  
  ```python
import sys
base = r"z:\github"
for repo in ("pyblish", "pyblish-maya", "pyblish-endpoint", "pyblish-qml"):
    sys.path.insert(0, os.path.join(base, repo))
```

  *Where `base` points to where you initially cloned the libraries.

Once done, you should be able to `import` each library within Maya.

```python
import pyblish
import pyblish_maya
import pyblish_endpoint
import pyblish_qml
```

You also have the option of making these additions permanent. This is recommended as it means less work for your users and simplifies management for you.

**To permanently expose Pyblish**

1. Find your `userSetup.py`
2. Add the above `sys.path` modifications into it.

If your studio have a studio-wide `userSetup.py`, this would be the ideal place to store this in order to make Pyblish accessible by everyone sharing it.