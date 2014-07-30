![](https://dl.dropbox.com/s/6zpmsxhqirzt6to/extraction.png)

Extraction involves physically writing both resource and metadata to a temporary location on the local disk from a host application.

```bash
# Legend
  # RESOURCE: file, folder on disk
  # INSTANCE: imported resource within Maya
  # GENERATOR: host application producing the output files
```

### What to publish

During PHASE1, from within the GENERATOR, selected nodes are targeted for publish.

PHASE2 will allow further customisation of INSTANCES to be published by attaching a uniquely identifying property/attribute onto an INSTANCE. In the case of Maya, this may be implemented by adding an attribute - e.g. "publishable".

PHASE3 will support INSTANCES to be published as sequences/streams of data; such as pointcaches, images etc.

### Persistence

Upon extraction, instances are exported locally into the currently active user's HOME directory.

```bash
/home/marcus/.workspace/output_maya_marcus_140729_f03g4310c.ma
```

### Outgoing metadata

Each instance MAY involve a set of metadata relevant to its publish; e.g. source, author, dates. The metadata is stored either directly onto the asset being published:

```python
>>> my_asset = cmds.ls('myAsset')
>>> cmds.setAttr(my_asset, 'source', at='string')
>>> cmds.getAttr(my_asset, 'source')
```

Or with a side-car node.

```python
>>> sidecar = cmds.ls(my_asset + "|" + "publish_configuration")
```

### Instance discovery

Determining instance to publish can be done in one of the following methods:

- Selected
- Defined in-tool
- Defined in-instance