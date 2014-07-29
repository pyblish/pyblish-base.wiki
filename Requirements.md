![](http://www.photo-dictionary.com/photofiles/list/1376/10608toothbrush.jpg)

The overarching goal of Publish is for it to be agnostic to any particular host. It'll be run as a separate process and communicated to/from via inter-process communication using the ZeroMQ library.

See also [ZeroMQ](http://zeromq.org)

- `REQ01` RESOURCE MAY be validated
- `REQ02` RESOURCE MUST be positioned according to pre-defined criteria
- `REQ03` RESOURCE MAY be selectively validated
- `REQ04` RESOURCE MAY be configured prior to being published
- `REQ05` RESOURCE MAY be conformed to pre-defined criteria
- `REQ06` HOST MUST run as separate process
- `REQ07` HOST MUST run under Python 2.7
- `REQ08` HOST MUST run under PyQt5.x
- `REQ09` HOST MAY communicate with host via interprocess communication

```bash
# MAY means optional
# MUST means mandatory
```

#### [Next: Architecture >>](architecture)
