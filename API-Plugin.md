Plug-ins are snippets of code, discovered at run-time and defines the behaviour of Pyblish.

<br>
<br>
<br>

### Introduction

A plug-in represents an action to be performed on [[Instances|API Instance]] supported by any of it's [[families|API Plugin.families]].

<br>
<br>
<br>

### API

```yaml
hosts (list): Host support, e.g. ["maya"]
families (list): Family support, e.g. ["myFamily"]
name (str, optional): Printed name, may be used in graphical user interfaces
order (int, optional): Order in which this plug-in is processed.
optional (bool, optional): Whether or not plug-in can be skipped by the user.
```