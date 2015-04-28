Pyblish is a plug-in driven framework, which means that everything it does is done by plug-ins and that the surrounding library merely finds and triggers them at the opportune time. 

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