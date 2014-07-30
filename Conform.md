![](https://dl.dropbox.com/s/724z7ef1s5h3t6h/conform.png)

The act of standardising output.

- [Identifying destination](#identifying-the-destination)

#### Identifying the destination

Once a resource has been extracted, it is positioned according to standards defined throughout your organisation. The idea is for resources of similar or related type to conform to a similar set of standards, so as to facilitate automation.

For the time being, destinations are hard-coded into the [selection](selection) of each instance.

```bash
peter_AST.dest = published/peter/v001
```

The destination is resolved at run-time.

```python
# Example
import os
from maya import cmds

workspace = cmds.workspace(dir=True, query=True)  # /projects/spiderman/peter

for publishable in cmds.ls("*.publishable", objectsOnly=True):
    assert cmds.nodeType(publishable) == 'objectSet'
    
    dest = cmds.getAttr(publishable + ".destination")  # published/peter/v001
    dest = os.path.join(workspace, dest)
    dest = os.path.abspath(dest)  # /projects/spiderman/peter/published/peter/v001
```