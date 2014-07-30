![](https://dl.dropbox.com/s/2ndjlylzl4nvwze/requirements.png)

The overarching goal of Publish is for it to be agnostic to any particular host. It'll be run as a separate process and communicated to/from via inter-process communication using the ZeroMQ library.

See also [ZeroMQ](http://zeromq.org)

- `REQ01` RESOURCE MAY be validated
- `REQ02` RESOURCE MUST be positioned according to pre-defined criteria
- `REQ03` RESOURCE MAY be selectively validated
- `REQ04` RESOURCE MAY be configured prior to being published
- `REQ05` RESOURCE MAY be conformed to pre-defined criteria
- `REQ06` APP MUST run as separate process
- `REQ07` APP MUST run under Python 2.7
- `REQ08` APP MUST run under PyQt5.x
- `REQ09` APP MAY communicate with HOST via interprocess communication
- `REQ10` [SELECTION](selection) MUST facilitate arbitrary predicates

```bash
# REQ: Requirement
# MAY: means optional
# MUST: means mandatory
# APP: Publish, the application
# SELECTION: Part of publishing process
```

#### [Next: Architecture >>](architecture)
