Plug-ins are snippets of code, discovered at run-time and defines the behaviour of Pyblish.

<br>
<br>
<br>

### Introduction

Pyblish revolves around plug-ins. Each plug-in is meant to encapsulate a requirement in your organisation and together to form a codified version of all conventions.

<br>
<br>
<br>

### Data

These data members are included.

| Data                  | Description
|-----------------------|-------------------------------------------
| currentFile          | Current working file
| workspaceDir         | Higher-level directory of current file
| user                  | Currently logged on user
| cwd                   | Current working directory (of Python interpreter)

**Example**

```python
>>> import pyblish.util
>>> context = pyblish.util.select()
>>> print context.data("currentFile")
```