<p align="center">
[[https://cloud.githubusercontent.com/assets/2152766/6023668/f504a28c-abbd-11e4-82a9-21535f998a37.png|width=250px|frame|align=center]]
</p>

# Overview

Installing Pyblish is a matter of simply running pip.

```bash
$ pip install pyblish
```

But in an enterprise environment, there are typically more requirements in play that requires us as maintainers to jump through a few hoops so as to make our lives easier. One of those things is installing libraries on many many computers and for it to operate identically on each one.

This guide will show you what these hoops look like and how you can jump through them. It will assume you are running Windows and Maya, in an environment where all workstations have access to a common network drive.

> It's assumed you are *not* launching your applications through any form of wrapper/bootstrap, such as a launcher or handmade `.bat` script. If you are, some of the below can be simplified with a little creativity.

<br>
<br>
<br>

# Step 1/3 - Installing the libraries

A vanilla `pip install` is best for learning about and testing Pyblish in a closed, personal environment, as it will install it locally into the system-wide repository of Python packages.

In this case however, we have two variables that differ.

- We'll need to have access to Pyblish from within Maya
- We'd like to have access to Pyblish from a network location.

Thus it is recommended to pull directly from source so as to reap the benefits of bleeding-edge updates.

**Cloning the libraries from a terminal**

1. Launch a terminal
2. Type this in

  ```bash
$ c:
$ mkdir github  # Or whichever parent directory you prefer
$ cd github
$ git clone https://github.com/abstractfactory/pyblish.git
$ git clone https://github.com/abstractfactory/pyblish-maya.git
$ git clone https://github.com/pyblish/pyblish-endpoint.git
$ git clone https://github.com/pyblish/pyblish-qml.git
$ git clone https://github.com/pyqt/python-qt5.git
```

> Note that `python-qt5` takes a minute to clone and takes up around 50mb.

<br>
<br>
<br>

# Step 2/3 - Exposing Pyblish to Maya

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
import os
import sys
base = r"c:\pyblish"
for repo in ("pyblish", "pyblish-maya", "pyblish-endpoint", "pyblish-qml"):
    # Expose libraries to Maya.
    sys.path.insert(0, os.path.join(base, repo))

    # Also expose libraries to any child processes of Maya (such as our GUI)
    os.environ["PYTHONPATH"] += ";" + os.path.join(base, repo)


# This is required by our GUI, but not Maya
os.environ["PYTHONPATH"] += ";" + os.path.join(base, "python-qt5")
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

<br>
<br>
<br>

# Step 3/3 - Integrating Pyblish into Maya

The integration is optional but may help your users to get publishing sooner. It takes the form of two file-menu items - "Pyblish" and "Validate".

**To add the file-menu item**

1. Append the following to our `userSetup.py`

 ```python
import pyblish_maya
pyblish_maya.setup()
```
2. Next time you run Maya, you should be seeing a `Publish` and `Validate` menu item in your File-menu.
3. Click the option-box next to the `Publish` menu-item to make sure everything is working. You should be seeing a blank GUI, with a few plug-ins to the right.

  ![image](https://cloud.githubusercontent.com/assets/2152766/6020724/4122c976-aba7-11e4-9513-58b0f40f9fc5.png)

# Summary

And that's about it. You now have access to Pyblish on any computer across your organisation with access to this one folder.

```bash
c:\pyblish
```

In this guide, it's assumed that your networked location is "mapped". I.e. has an associated drive-letter, such as `Z:\` or `X:\`.

# FAQ

> ImportError: DLL load failed: The specified module could not be found.

The PyQt5 version you just installed was compiled with Visual Studio 2013 and thus requires that you also install the Microsoft Visual C++ 2013 Redistributable for 64-bit machines.

If you don't have this installed, you might be seeing this error. 

You can install it from here:

- http://www.microsoft.com/en-us/download/details.aspx?id=40784

This would install it into your local machine, but as we're interested in getting PyQt5 working from a networked location, we can't rely on local installs.

In an upcoming version of the PyQt5 installation, this will no longer necessary, but until then you can insulate your installation by including the re-distributable manually.

**Manually insulate your installation**

1. Install the re-distributable
2. Copy `c:\Windows\System32\msvcr120.dll` into the `PyQt5` directory of your `python-qt5` repository that we cloned above.

  ```bash
  # E.g.
  c:\pyblish\python-qt5\PyQt5\msvcr120.dll
  ```

You should now be able to run PyQt5 by simply including this repository onto your `PYTHONPATH`.

> This application failed to start because it could not find or load the Qt platform plugin "windows".

If you're seeing this error, you might need an additional environment variable added to the `userSetup.py` above.

```python
# We'll need this for the GUI
...
os.environ['QT_QPA_PLATFORM_PLUGIN_PATH'] = os.path.join(base, "python-qt5", "PyQt5", "plugins", "platforms")
```

More information [**here**](https://github.com/pyqt/python-qt5/issues/2)