A [[Selector|API Selector]] strategy used to compartmentalise assets from their surrounding.

<br>
<br>
<br>

## Goals

The Freelance Pattern is designed to separate an asset from it's surrounding. To include as much unique information as is relevant or needed for an asset to perform in isolation, without dependence on circumstances or external resources.

The primary goals of the Freelance Pattern is to facilitate re-use and provide for flexible tools development.

<br>
<br>
<br>

## Implementation

```python
"""Freelance Strategy

Metadata is made available through the asset
prior to publishing.

"""

import pyblish.api as pyblish

# Host-bound module, such as maya, nuke and clarisse
from host import cmds


class SelectInstances(pyblish.Selector):
    hosts = ["*"]

    def process_context(self, context):
        node = cmds.ls(type="objectSet")[0]
        family = cmds.getAttr(node + ".family")
        name = cmds.getAttr(node + ".name")

        instance = context.create_instance(name)
        instance.set_data("family", family)

```