![](https://dl.dropbox.com/s/2ygoh866a92ccr8/plugin2.jpg)

Plug-ins are minimal implementations of abstract classes provided by Publish. Each plug-in is optional and discovered at run-time and adds to the overall behaviour and potential of Publish.

- [Overview](#overview)
 - [Architecture](#architecture)
 - [Incompatible plug-ins](#incompatible-plug-ins)

# Overview

The idea of plug-ins is to allow for an initial set of features provided by us developers to be extended by a third-party and to facilitate the sharing of extensions.

## Architecture

```bash
# Plug-in Interface
 _______________
| <<Validator>> |
|---------------|
| families      o
| hosts         o
| version       o
|---------------|
| process()     o
| fix()         o
|_______________|
```

Plug-ins are stored in a flat directory, e.g.

```
validators/
    validate_something.py
    validate_something_else.py
```

Multiple directories are added via the API.

```python
# API
>>> import publish.plugin
>>> import publish.abstract
>>> publish.plugin.register_plugin_path(validators_path)
>>> validators = plugins.discover(type='validators')
>>> for validator in validators:
...     assert issubclass(validator, publish.abstract.Validator)
```

All plugins prefixed *"validate_"* will get picked up by the discovery mechanism as a plug-in for validators. Once picked up, it will be checked for consistency with the above interface. The same goes for other plug-ins:

```bash
# Example layout
plugins/
    validate_something.py
    select_something.py
    extract_something.py
    conform_something.py
```

```bash
# Lookup patterns
Selectors = ^select_.*\.py$
Validators = ^validate_.*\.py$
Extractors = ^extract_.*\.py$
Conforms = ^conform_.*\.py$
```

## Incompatible plug-ins

Some plug-ins may use modules only available within a host; such as the `maya.cmds` of Autodesk Maya. These are simply discarded upon discovery. Another reason for discarding a plug-in may be due to an incompatible or incomplete interface.