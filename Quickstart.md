
![](https://cloud.githubusercontent.com/assets/2152766/7021167/f893ebd0-dd16-11e4-9ae2-bc23b4767f98.gif)

This page will take you through quickly getting started with Pyblish.

**See also**

- [[Introduction]]
- [Conceptual introduction to Pyblish](https://github.com/pyblish/pyblish/wiki/Getting-Started)

<br>
<br>
<br>

# Basics

To register a series of plug-ins, store them in a folder following the [[naming convention|Naming Convention]] and register them with Pyblish either by appending to an environment variable or calling the registration function.

```python
path = r"c:\my_plugins"

# Register
import pyblish.api
pyblish.api.register_plugin_path(path)

# Or append to environment
import os
os.environ["PYBLISHPLUGINPATH"] = path
```

You can see all plug-ins that Pyblish finds using [`discover()`][discover].

```python
import pyblish.api
plugins = pyblish.api.discover()
```

You can list all paths from which plug-ins were discovered using [`plugin_paths()`][plugin_paths].

```python
import pyblish.api
paths = pyblish.api.plugin_paths()
```

And you can find all instances found by your selectors using `select()`.

```python
import pyblish.util
context = pyblish.util.select()
```

The [`Context`][context] is a `list` subclass and contains all currently "selected" instances.

And here is what a [[selector|API-Selector]] might look like.

**select_my_instance.py**

```python
import pyblish.api
class SelectMyInstance(pyblish.api.Selector):
    hosts = ["python"]  # Name of current executable
    def process_context(self, context):
        context.create_instance(name="MyInstance")
```

[selector]: https://github.com/pyblish/pyblish/wiki/API-Selector
[discover]: http://docs.pyblish.com/en/latest/#pyblish.plugin.discover
[context]: http://docs.pyblish.com/en/latest/#context
[plugin_paths]: http://docs.pyblish.com/en/latest/#plugin-paths

<br>
<br>
<br>

# Associate Instances with Plug-ins

You can then associate an [[Instance|API-Instance]] with another plug-in via their [[family|family]].

**select_my_instance.py**

```python
import pyblish.api
class SelectMyInstance(pyblish.api.Selector):
    hosts = ["python"]
    def process_context(self, context):
        instance = context.create_instance(name="MyInstance")
        instance.set_data("family", "myfamily")
```

**validate_instance.py**

```python
import pyblish.api
class ValidateInstance(pyblish.api.Validator):
    hosts = ["python"]
    families = ["myfamily"]
    def process_instance(self, instance):
        if instance.name != "MyInstance":
            raise pyblish.api.ValidationError("%s not valid" % instance.name)
```

To test it out, you can [[validate|API-Validator]].

```python
import pyblish.util
pyblish.util.validate()
```

[family]: https://github.com/pyblish/pyblish/wiki/Family
[validate]: https://github.com/pyblish/pyblish/wiki/API-Validator
[instance]: https://github.com/pyblish/pyblish/wiki/API-Instance

<br>
<br>
<br>

# Integrations

To validate instances in a host such as Autodesk Maya, simply add it's executable to the [[hosts|Hosts]] variable of your plug-in.

```python
import pyblish.api
class SelectMyInstance(pyblish.api.Selector):
    hosts = ["python", "maya"]
    def process_context(self, context):
        instance = context.create_instance(name="MyInstance")
        instance.set_data("family", "myfamily")
```

Now you can select instances from within Maya.

```python
import pyblish.util
context = pyblish.util.select()
```

As the plug-in will now run within the given host, we are free to utilise any libraries it provides.

```python
import pyblish.api
from maya import cmds

class SelectMyInstance(pyblish.api.Selector):
    hosts = ["maya"]  # Only compatible with Maya
    def process_context(self, context):
        instance = context.create_instance(name="MyInstance")
        instance.set_data("family", "myfamily")

        for node in cmds.ls():
            instance.add(node)
```

> Note that as we import a Maya-specific library, the plug-in is no longer compatible outside of Maya.

With host-specific data added to an instance, we can now perform host-specific validations to it as well.

```python
import pyblish.api
from maya import cmds

class ValidateInstance(pyblish.api.Validator):
    hosts = ["maya"]
    families = ["myfamily"]
    def process_instance(self, instance):
        if not "MyNode" in instance:
            raise pyblish.api.ValidationError("'MyNode' must exist in Maya scene")
```

Now, any Maya scene that does *not* contain a node called `MyNode` is deemed invalid and will produce a report saying that it is invalid.

```python
import pyblish.util
pyblish.util.validate()
```