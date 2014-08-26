I just came across an interesting feature of Python that I'd never heard about before and figure I'd initiate a discussion about the prospect of using it for Publish.

# The Problem

The problem is related to dividing our project into individual repositories and thus ending up with lots of top-level packages on the users file-system. For example, if we split up the project without making it a namespace package, it may look something like this:

- [ ] ![dir][] publish
- [ ] ![dir][] publishmaya
- [ ] ![dir][] publishhoudini
- [ ] ![dir][] publishasana

```python
import publish.backend
import publishmaya
import publishasana
```

To install, we could do

```bash
$ pip install publish
$ pip install publish-maya
```

# The Solution

- [ ] ![dir][] publish.main
- [ ] ![dir][] publish.maya
- [ ] ![dir][] publish.houdini
- [ ] ![dir][] publish.asana

If we instead split Publish up as a namespace package, we could get the same benefits as with separated repositories and instead end up with:

```python
import publish.main
import publish.maya
import publish.asana
```

That is, maintaining everything within a single namespace - `publish`

Development, distribution and installation works similarly.

```bash
$ pip install publish.main
$ pip install publish.maya
$ pip install publish.asana
```

With the added benefit of opening up for using "publish.main" or similar as opposed to "pypublish" as "publish" is already occupied.

# How it works

A namespace package is..

> ..a mechanism for splitting a single Python package across multiple directories on disk. - PEP420

**References**

- [stackoverflow.com](http://stackoverflow.com/questions/1675734/how-do-i-create-a-namespace-package-in-python)
- [PEP420](http://legacy.python.org/dev/peps/pep-0420/)
- [pythonhosted.org](https://pythonhosted.org/setuptools/setuptools.html#namespace-packages)
- [labs.oreilly](http://chimera.labs.oreilly.com/books/1230000000393/ch10.html#_discussion_172)
- [wyattbaldwin.com](http://wyattbaldwin.com/2014/02/07/pep-420-namespace-packages-somewhat-surprising/)

Which in practice means that we can do:

```bash
$ pip install publish.main
```

At this point, we've got what we would expect:

```python
>>> import publish.main
```

Which, when installed, looks like this:

- [ ] ![dir][] `site-packages`
  - [ ] ![dir][] `publish`
    - [ ] ![dir][] `main`
      - [ ] ![file][]` __init__.py`

> Note that there is no ![file][] `__init__.py` in ![dir][] `publish`.
[dir]: https://cloud.githubusercontent.com/assets/2152766/4041935/76446912-2cfd-11e4-8f04-df5e00e861ff.png
[file]: https://cloud.githubusercontent.com/assets/2152766/4041938/82aabf1c-2cfd-11e4-8625-490f55adccab.png


However, we can't do:

```python
>>> import publish.maya
ImportError("No module named maya")
```

Until we do:

```bash
$ pip install publish.maya
```

Which installs an additional sub-package of `publish`, as such:

```python
>>> import publish.maya
```

So now the install looks like this:

- [ ] ![dir][] `site-packages`
  - [ ] ![dir][] `publish`
    - [ ] ![dir][] `main`
      - [ ] ![file][]` __init__.py`
    - [ ] ![dir][] `maya`
      - [ ] ![file][]` __init__.py`

# Conclusion

I've never worked with this before and so it's possibly buggy or illogical in other fronts. The only benefit I can think of is cosmetic, can you think of anything else?

I got inspired by this repository, which is distributed as a namespace package:

- https://github.com/pyQode

So, question is, cool or not cool?