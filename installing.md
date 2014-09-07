The integration runs on-top of the main Pyblish Python library which we can install via the command-line. Browse to a directory in which you'd like to install Pyblish and run the following command:

```bash
$ cd github
$ git clone https://github.com/abstractfactory/pyblish.git
```

Typically, when installing a Python library it would appear together with your other Python libraries within `site-packages`.

```bash
# For example
c:/Python27/Lib/site-packages/pyblish
```

But since this is the developer installation of Pyblish, we'll have to expose the library on our own. To do this, append the repository you just downloaded above to your PYTHONPATH environment variable. If you haven't got a PYTHONPATH variable, simply create one.

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:/github/pyblish
```

> For help with adding environment variables on Windows, see here: http://www.computerhope.com/issues/ch000549.htm
