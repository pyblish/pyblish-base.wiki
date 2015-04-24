A [[Selector|API Selector]] pattern used to compartmentalise assets from their surrounding.

<br>
<br>
<br>

# Motivation

When looking to reuse an asset developed at one point in a project started at another, you can de-couple an asset from it's surrounding and circumstance by embedding relevant information within the asset.

<br>
<br>
<br>

# Implementation

```python
"""Freelance Pattern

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