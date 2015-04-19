Plug-ins are snippets of code, discovered at run-time and defines the behaviour of Pyblish.

<br>
<br>
<br>

# Introduction

Pyblish revolves around plug-ins. Each plug-in is meant to encapsulate a requirement in your organisation and together to form a codified version of all conventions.

### Architecture

```bash
# interface
 ____________________
| <<Validator>>      |
|--------------------|
| families           o
| hosts              o
|--------------------|
| process_context()  |
| process_instance() |
|____________________|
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
>>> import pyblish.plugin
>>> import pyblish.abstract
>>> pyblish.plugin.register_plugin_path(validators_path)
>>> validators = plugins.discover(type='validators')
>>> for validator in validators:
...     assert issubclass(validator, pyblish.abstract.Validator)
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

## Attributes

Some attributes are included and assumed throughout plugins.

| Attribute             | Description
|-----------------------|------------------------------------------
| family
| hosts
| version
| requires


## Data

These data members are assumed and included.

| Data                  | Description
|-----------------------|-------------------------------------------
| currentFile          | Current working file
| workspaceDir         | Higher-level directory of current file
| user                  | Currently logged on user
| cwd                   | Current working directory (of Python interpreter)
