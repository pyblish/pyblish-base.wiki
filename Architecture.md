![](http://i2.wp.com/listverse.com/wp-content/uploads/2012/11/1000%2520Zaha%2520Nuragic%2520water%2520level%2520view.jpeg)

```bash
 __________            ____________
|          |          |            |
|   HOST   | -------> | Filesystem |
|__________|          |____________|
```

```bash
# Maya is used here as an example, but the concepts should also apply to other DCCs
```

Configuration is stored per instance within the HOST. For example, a character within Maya is located under the node:

```
Peter
```

`Peter` then contains Maya attributes, specifying its details in the scene; such as who the author is, when it was first created and last updated. This information is then exported along with the physical resource itself - be it exported as an asset, animation or cache.

```bash
# Vertical bar (|) denotes metadata <resource>|<metadata>
Peter|loaded_date
Peter|updated_date
Peter|author
Peter|source
Peter|protocol
```

The same applies to publishing time-dependent resources; such as animation (curves) or deformation (pointcache).

```
Peter|startFrame
Peter|endFrame
Peter|handles
```

### Messaging

Publish is run as an external process and communicates with the HOST via inter-process communication.

```bash
# Legend
____ Solid lines represents user actions.
---- Dotted lines represent background non-interactive messages.
```

![](https://dl.dropbox.com/s/1497vfctdjm31xc/uml_process_messages.png)

#### [Next: Process >>](process)