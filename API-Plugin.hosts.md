Supported hosts.

<br>
<br>
<br>

### Introduction

There are three ways in which a plug-in may be associated with a particular set of data.

1. By availability
1. By host
1. By family

Availability is determined by registering a given plug-in to Pyblish, for example by calling [[`register_plugin_path()`|API register_plugin_path]]. Once a plug-in is made available, it must also match the currently running host.

```python
class MyPlugin(...):
  hosts = ["maya"]
```

If the host matches, a plug-in is put to the final test; it's supported families.

```python
class MyPlugin(...):
  families = ["myFamily"]
```

<br>
<br>
<br>

### Implementation

Each integration provides support for a given host, for detailed information about plug-ins in a particular host, see its corresponding documentation.

- See [Pyblish X][x] for summary and links to integrations.

[x]: https://github.com/pyblish/pyblish-x/wiki/Modularisation#organisation