This guide is about installing the developer version of Pyblish, and how to get it up and running with the integration for Autodesk Maya.

Before we start, here's what you'll need:
- Python 2.7
- Git


### Installing Pyblish

Via the command-line, browse to a directory in which you'd like to install Pyblish and run the following command:

```bash
$ cd mydirectory
$ git clone https://github.com/abstractfactory/pyblish.git
```

Typically, when installing a Python library it would appear together with your other Python libraries within `site-packages`.

```bash
# For example
c:\Python27\Lib\site-packages\my_package
```

But since this is the developer installation of Pyblish, we'll have to expose the library on our own. To do this, append the repository you downloaded above to your PYTHONPATH environment variable. If you haven't got a PYTHONPATH variable, simply create one.

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:\mydirectory\pyblish
```

> For help with adding environment variables on Windows, see here: http://www.computerhope.com/issues/ch000549.htm

# Installing Pyblish for Maya

As before, via the command-line, either stay in the same directory as before, or browse to where you'd like to install the Maya integration and run:

```bash
$ git clone https://github.com/abstractfactory/pyblish-maya.git
```

As before, append this path to your PYTHONPATH as well. In addition, append the inner directory `pythonpath` as well. This is what will append a file-menu item to your Maya File menu so that you can publish.

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:\mydirectory\pyblish-maya
$ setx PYTHONPATH=%PYTHONPATH%;c:\mydirectory\pyblish-maya\pyblish_maya\pythonpath
```

# Testing things out

Your developer environment is now complete and we can test things out. When you open up Maya, you should have a menu item within your File menu that says "Publish" and one directly below it which reads "Validate". This is how you'll have access to Pyblish from within Maya.

> If you aren't seeing the menu-item, something may have gone wrong when adding the environment variables. See [[Troubleshooting|troubleshooting]] for known issues.
