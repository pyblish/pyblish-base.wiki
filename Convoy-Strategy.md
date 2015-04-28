A [[Selector|API Selector]] strategy used to limit the amount of influence required by selection.

<br>
<br>
<br>

## Goals

The Convoy Strategy is designed to make use of naming conventions to identify and separate between types of data.

<br>
<br>
<br>

## Implementation

```python
"""Convoy Strategy

Naming convention is used to identify type of data.

"""

import pyblish.api as pyblish

# Host-bound module, such as maya, nuke and clarisse
from host import cmds


class SelectInstances(pyblish.Selector):
    hosts = ["*"]

    def process_context(self, context):
        family = "rig"
        node = cmds.ls("*_%s" % family.upper())[0] # E.g. Richard_RIG
        instance = context.create_instance(node)
        instance.set_data("family", family)
```