![](http://i2.wp.com/listverse.com/wp-content/uploads/2012/11/1000%2520Zaha%2520Nuragic%2520water%2520level%2520view.jpeg)

```bash
# Maya is used here as an example, but the concepts should also apply to other DCCs
```

```bash
 __________            _____________
|          |          |             |
|   HOST   | -------> | File-system |
|__________|          |_____________|
```


Configuration is stored per instance within the HOST. For example, a character within Maya is located under the node:

```
Peter
```

`Peter` then contains Maya attributes, specifying its details in the scene; such as its type, when it was first created and last updated. This information is then exported along with the physical resource itself - be it exported as an asset, animation or cache.

```json
{
  "loadedDate": "2014-07-30, 08:59:01:121",
  "updatedDate": "2014-07-02, 11:51:1:67", 
  "author": "mottosso",
  "source": "/root/project/asset/file.ma",
  "protocol": "studiox"
}
```

The same applies to publishing time-dependent resources; such as animation (curves) or deformation (pointcache).

```json
{
  "startFrame": 1001,
  "endFrame": 1078,
  "handles": 10
}
```

### Sequence

Publish is run as an external process and communicates with the HOST via inter-process communication. Upon launch from within a HOST, endpoint information is passed to Publish; i.e. a port number.

```bash
# Endpoint
127.0.0.1:12345
```

The endpoint represents where HOST is currently listening for messages. Once a connection has been established, USER may instruct HOST to perform a publication of instances.

```bash
# Legend
____ Solid lines represents user actions.
---- Dotted lines represent background non-interactive messages.
```

![](https://dl.dropbox.com/s/1497vfctdjm31xc/uml_process_messages.png)

### Metadata

The end result of a published INSTANCE is a complete recording of the current environment in which the INSTANCE was originally created along with a hint (link) towards its history.

Some metadata is present in each INSTANCE, some in the APP and some in the environment which the INSTANCE is currently in; such as the currently logged on user.

| Source    | Key            | Value
|-----------|----------------|-------
| INSTANCE  | type           | model, animation, pointcache
| INSTANCE  | modifiedDate   | yy-mm-dd-h-m-s
| INSTANCE  | loadedDate     | yy-mm-dd-h-m-s
| OS        | user           | mottosso, liju
| OS        | time
| HOST      | tempDest       | where to store temporary files
| TOOL      | dest           | where to copy published INSTANCES

#### [Next: Process >>](process)