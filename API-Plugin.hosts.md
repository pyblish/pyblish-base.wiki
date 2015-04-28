Supported hosts.

<br>
<br>
<br>

### Introduction

Read about the architecture of plug-ins for a better understanding of the `hosts` attribute.

- [[Plug-in System|Plugin System]]

<br>
<br>
<br>

### Implementation

Each integration provides support for a given host, for detailed information about plug-ins in a particular host, see its corresponding documentation.

```python
class MyPlugin(...):
   hosts = ["maya"]
```

**See also**

- [[Plug-in System|Plugin System]]
- [Pyblish X][x]

[x]: https://github.com/pyblish/pyblish-x/wiki/Modularisation#organisation