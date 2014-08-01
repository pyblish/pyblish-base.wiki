![](https://dl.dropbox.com/s/6zpmsxhqirzt6to/extraction.png)

Extraction involves physically writing both resource and metadata to a publicly accessible location from a host application, so that it may be further processed by surrounding pipeline tools.

- [Identifying destination](#identifying-the-destination)

**Resulting hierarchy**

```bash
workspace/
    scenes/
        ...
        scene_file_v082.ma
        scene_file_v083.ma
    published/
        ...
        140801_1823_1734/
            140801_1823_1734.ma
            140801_1823_1734.mb
            140801_1823_1734.obj
        140801_1824_2516/
            140801_1824_2516.ma
            140801_1824_2516.mb
            140801_1824_2516.obj

```

#### Identifying the destination

Once a resource has been extracted, it is positioned according to standards defined throughout your organisation. The idea is for resources of similar or related type to conform to a similar set of standards, so as to facilitate automation.

```python
# Example
import os
from maya import cmds

# Publishes are defaulted to the root of the currently active project.
workspace = cmds.workspace(dir=True, query=True)
prefix = 'published'

# Publishable INSTANCES are marked with user-defined attribute.
for publishable in cmds.ls("*.publishable", objectsOnly=True):
    assert cmds.nodeType(publishable) == 'objectSet'
    
    destination = workspace

    # Name of outgoing INSTANCE is defaulted to name of objectSet.
    dest = os.path.join(destination, prefix, publishable)  # /workspace/published/diver
```

#### Overrides

Default ensure that publishing is always a viable option. The idea is for overrides to facilitate any custom behaviour. Here is an example of overriding the destination of INSTANCES:

```python
workspace = cmds.workspace(dir=True, query=True)
prefix = 'published'

# Publishable INSTANCES are marked with user-defined attribute.
for publishable in cmds.ls("*.publishable", objectsOnly=True):
    assert cmds.nodeType(publishable) == 'objectSet'
    
    # Overriding destination
    try:
        destination = cmds.getAttr(publishable + ".dest")
    except ValueError:
        destination = workspace

    if not os.path.isabs(destination):
         destination = os.path.join(workspace, destination)
         destination = os.path.abspath(destination)  # Getting rid of ..
    
    # Overriding name
    try:
        name = cmds.getAttr(publishable + ".name")
    except ValueError:
        name = publishable

    # Name of outgoing INSTANCE is defaulted to name of objectSet.
    dest = os.path.join(destination, prefix, name)  # /workspace/published/diver

```

### Configuration

Some parts are stored outside of HOSTS.

**config.yaml**

```yaml
prefix: published
```

#### [Next: Conform >>](conform)