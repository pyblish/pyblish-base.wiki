### Publish

Definition:
- Resource = any file or folder representing content.
- Asset = a specialisation of a resource, e.g. character, vehicle, rig

#### Requirements

- `REQ01` Resource MAY be validated
- `REQ02` Resource MUST be positioned according to pre-defined criteria
- `REQ03` Resource MAY be selectively validated
- `REQ04` Resource MAY be configured prior to being published
- `REQ05` Resource MAY be conformed to pre-defined criteria

```bash
# MAY means optional
# MUST means mandatory
```

#### Architecture

```bash
# Maya is used here as an example, but the concepts should also apply to other DCCs
```

Configuration is stored per resource within the host. For example, a character within Maya is located under the node:

```
/characters/Peter
```

`Peter` then contains Maya attributes, specifying its details in the scene; such as who the author is, when it was first created and last updated. This information is then exported along with the physical resource itself - be it exported as an asset, animation or cache.

```bash
# Vertical bar (|) denotes metadata <resource>|<metadata>
/characters/Peter|loaded
/characters/Peter|updated
/characters/Peter|author
/characters/Peter|source
/characters/Peter|protocol
```

The same applies to publishing time-dependent resources; such as animation (curves) or deformation (pointcache).

```
/characters/Peter|startFrame
/characters/Peter|endFrame
/characters/Peter|handles
```