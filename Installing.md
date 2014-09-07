[[/images/pyblish_install.png]]

# Installation

The best way to learn anything is to try things out. So let's get Pyblish installed!

```bash
# Pyblish is a regular Python package, available on PyPI
$ pip install pyblish
```

To test things out, let's try and import our newly installed package.

```python
Python 2.7.7 (default, Jun  1 2014, 14:21:57)
Type "help", "copyright", "credits" or "license" for more information.
>>> import pyblish
>>> pyblish.version
'0.1.16'
```

> If this isn't the results you've got, head on over to [[Troubleshooting|end-user-troubleshooting]] and we'll try and get things sorted.

For a gold star, run the included test-suite.

```cmd
$ cd c:\Python27\Lib\site-packages\pyblish
$ python -m pyblish.vendor.nose --verbose --exclude=vendor --with-doctest
The data() interface works ... ok
Config works as expected ... ok
Main interface works ... ok
...

----------------------------------------------------------------------
Ran 25 tests in 0.071s
```

Unless it said anything except how many tests it ran, you're good to go!

# Integrations

You've just installed Pyblish, but Pyblish isn't much without any of its integrations. Head on over to our Autodesk Maya integration for further instructions on how to get setup.

[![](https://github.com/abstractfactory/pyblish/wiki/images/maya-pyblish.png)][maya]

If you have any other integrations in mind, do let us know and we'll get you set up on developing your very own integration with Pyblish!

[maya]: https://github.com/abstractfactory/pyblish-maya/wiki

# Learn more

- [[How it all works|end-user-how-pyblish-works]]
- [[Configuring Pyblish|end-user-configuration]]
- [[Extending Pyblish|end-user-plugins]]
- [[Contributing to Pyblish|end-user-contributing]]

### [[How it all works >>|end-user-how-pyblish-works]]