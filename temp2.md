Ok, here's what I think happened.

QML distinguishes between files that are local, to those that are remote. When a local file is loaded, the call to load blocks until it's done. Conversely, when it finds that a file is remote, it loads asynchronously; i.e. without blocking. Which causes `engine.rootObject()[0]` to grab the 0th index *before* the `engine` has loaded the root object. Later on, when it's finished, the app will already have crashed.

# Changes

I've made minor tweaks to QML and Endpoint, tested it in a clean environment (see video) and setup a remote and incredibly slow network to load the QML files from, and everything works well.

- [Full walk-through in a clean environment (3x speed)](https://www.dropbox.com/s/i8ebo6ey4az7ivk/pyblish-suite-0.1.0.mp4?dl=0)

# Next step

I've updated [Pyblish Suite](https://github.com/pyblish/pyblish-suite) with the current stable version of *all* libraries. We'll clone this, keeping PyQt5 from before, as it was already working.

```bash
$ z:
$ git clone https://github.com/pyblish/pyblish-suite.git
$ cd pyblish-suite
$ git submodule init
$ git submodule update  # This will do the actual cloning of each child repository
```

Before we head into Maya, let's make sure it works standalone.

We'll need to append each to PYTHONPATH, and run Pyblish QML.

**In the pyblish-suite dir, make a `env.bat` with this**

```bash
echo off
set PYTHONPATH=%cd%\pyblish
set PYTHONPATH=%PYTHONPATH%;%cd%\pyblish-endpoint
set PYTHONPATH=%PYTHONPATH%;%cd%\pyblish-qml
set PYTHONPATH=%PYTHONPATH%;Z:\full\path\to\PyQt5
```

Replace the last one with the actual path to PyQt5.

## Test

If everything is in order, you should be able to run this.

- https://gist.github.com/mottosso/807915b41e9c3aeffa4e

```bash
$ test.py
Python is located at: c:\Python27\python.exe
Tests completed successfully
```

If not, let's figure out why. If yes, let's move on to testing the GUI. In the same terminal (still), run this.

```bash
$ env.bat
$ z:\custom_python\python.exe -m pyblish_endpoint
```

Then, in a *new* terminal, go to the same directory, and then:

```bash
$ env.bat
$ z:\custom_python\python.exe -m pyblish_qml.app
```

You should now have a pretty GUI up and running.

![image](https://cloud.githubusercontent.com/assets/2152766/6252638/a7187bb6-b793-11e4-888a-268a46d5ece5.png)
