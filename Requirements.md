![](https://raw.githubusercontent.com/abstractfactory/publish/master/images/requirements.png)

The overarching goal of Publish is for it to be agnostic to any particular host. It'll be run as a separate process and communicated to/from via inter-process communication using the ZeroMQ library.

See also [ZeroMQ](http://zeromq.org)

- `REQ01` RESOURCE MAY be validated
- `REQ02` POSITIONING MUST be configurable
- `REQ03` RESOURCE MAY be validated individually
- `REQ04` RESOURCE MAY be configured prior to being published
- `REQ05` CONFORM MUST be configurable
- `REQ06` APP MUST run as separate process
- `REQ07` APP MUST run under Python 2.7
- `REQ08` APP MUST run under PyQt5.x
- `REQ09` APP MAY communicate with HOST via interprocess communication
- `REQ10` [SELECTION](selection) MUST facilitate arbitrary predicates
- `REQ11` APP MAY be used as a command-line interface
- `REQ12` APP MAY be used as a Python library

```bash
# REQ: Requirement
# MAY: Means optional
# MUST: Means mandatory
# APP: Publish, the application
# SELECTION: Part of publishing process
# CONFORM: Part of publishing process
# POSITIONING: Moving resources
# USER: You
```

### `REQ01`

**Validation**

INSTANCES MUST pass through validations, prior to being extracted and conformed. A validation may be as simple as double-checking naming convention or ensuring normals point in the right direction.

### `REQ02`

**Positioning**

Positioning means to move files from one location to another. Typically this means from the local file-system onto a shared resource. Positioning MUST be configurable in that it may facilitate multiple end-points; e.g. arbitrary absolute paths.

```bash
/home/user/.workspace/tmp_publish_maya_fd35fs31.ma -> /server/published/Asset1.ma
```

### `REQ03`

**Selective validation**

USER may choose to validate individual instances on-demand. A typical use-case may be to validate only certain INSTANCES prior to being ready to publish a larger set of INSTANCES, so as to divide-and-conquer the number of steps needed to fix an entire scene.

### `REQ05`

**Conform**

Conform includes POSITIONING and TRANSFORMATION. Allow USER to configure where RESOURCES end up along with how to transform it.

#### [Next: Architecture >>](architecture)
