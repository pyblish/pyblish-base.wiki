A plug-in represents a collection of actions associated with a [[family|API family]].

<br>
<br>
<br>

# Introduction

# Interface

##### host

Indicate support for one or more hosts. The name of a host is computed from [[pyblish.plugin.current_host()|API current_host]] which is based on the executable of the currently running process.

```python
# Psuedo-code
import os
import sys
host = os.basename(sys.executable)
```