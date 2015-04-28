The content of an [[Instance|API Instance]] is a reflection of the content in the resulting file(s) on disk.

<br>
<br>
<br>

### Introduction

An instance may contain both content and metacontent, added via `.add()` and `.set_data()` respectively.

You can think of the contents of an instance like how bytes are the contents of a file, whereas metacontent represents additional information about an instance, such as author and time last modified.

When used within a host, the content typically refers to the part of a workspace that is to be published, such as a the physical nodes making up a character model or rig.

<br>
<br>
<br>

### Examples

```python
import pyblish.api

instance = pyblish.api.Instance(name="Car")
instance.add("wheels")
instance.add("engine")
```