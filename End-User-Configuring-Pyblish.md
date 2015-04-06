![](http://www.tfw2005.com/resources/attach/7/2/7/9/9/habee1_1275249355.jpg)

# Configuring Pyblish

Besides being completely driven by plug-in, Pyblish also provides options to be configured further. Primarily in the form of exposing the various plug-ins to your various circumstances. You can do that, let's find out how.

- [Custom paths](#custom-paths)
 - [Via Python](#custom-paths-via-python)
 - [Via configuration](#custom-paths-via-configuration)
   - [Configuration and its location](#Configuration-and-its-location)
 - [Via environment](#custom-paths-via-environment)

### Custom paths

The most important aspect of configuration is how you expose your plugins to your pipeline. As mentioned in [[the previous tutorial|Creating-Your-First-Plugin]], paths have three levels of configuration, each with its own benefits and disadvantages.

#### Custom paths via python

Exposing plug-ins via Python is known as *registering paths* and can be done like this:

```python
>>> import pyblish.api
>>> pyblish.api.register_plugin_path(r'c:\my_path')
```

You can manipulate the paths further with the following functions:

```python
>>> pyblish.api.deregister_plugin_path(r'c:\my_path')
>>> pyblish.api.deregister_all()
```

To inspect which paths are currently registered, you can use this:

```python
>>> pyblish.api.registered_paths
['c:\my_path']
```

To inspect ALL paths exposed to Pyblish, including those added via PUBLISHPLUGINPATH and configuration, you can use this:

```python
>>> pyblish.api.plugin_paths()
['c:\my_path', 'c:\my_configured_path', 'c:\my_environment_path']
```

This is can be great for debugging if you ever get lost in the midst of paths. You can also inspect configured paths individually:

```python
>>> pyblish.api.config
>>> pyblish.api.config.paths
['c:\my_configured_path']
```

Along with those added via the environment

```python
>>> import os
>>> os.environ['PYBLISHPLUGINPATH']
'c:\my_environment_path'
```

### Custom paths via environment

You may also inject plug-in paths directly into your environment. These will get picked up by Pyblish at run-time and augment any pre-existing paths already exposed via Python or configuration.

This is particularly helpful if you launch processes via a [wrapper][], which you can configure to append plugins relevant to your particular project.

```python
import os
import subprocess

custom_environment = os.environ.copy()
custom_environment['PYBLISHPLUGINPATH'] = "c:\spiderman_plugins"

subprocess.Popen('maya', env=custom_environment)
```

- See also [Python subprocess/Popen with a modified environment][env]

[env]: http://stackoverflow.com/questions/2231227/python-subprocess-popen-with-a-modified-environment
[wrapper]: https://github.com/abstractfactory/pyblish/wiki/Glossary#wrapperbootstrapper