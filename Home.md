### Publish

An experiment in a feature-film strength publishing application, built for platform, software and language agnosticism but initially targeting the Autodesk Maya (> 2008) platform.

```bash
# resource = any file or folder representing content.
# asset = a specialisation of a resource, e.g. character, vehicle, rig
```

#### Requirements

- `REQ01` Resource MAY be validated
- `REQ02` Resource MUST be positioned according to pre-defined criteria
- `REQ03` Resource MAY be selectively validated
- `REQ04` Resource MAY be configured prior to being published
- `REQ05` Resource MAY be conformed to pre-defined criteria
- `REQ06` App MUST run as separate process
- `REQ07` App MUST run under Python 2.7
- `REQ08` App MUST run under PyQt5.x
- `REQ09` App MAY communicate with host via interprocess communication

```bash
# MAY means optional
# MUST means mandatory
```

#### Architecture

```bash
 __________            ____________
|          |          |            |
|   Maya   | -------> | Filesystem |
|__________|          |____________|
```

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

### Process

Resources pass through three stages; validation, extraction and conform.

```bash
 ________________            ____________            _________
|                |          |            |          |         |
|   Validation   | -------> | Extraction | -------> | Conform |
|________________|          |____________|          |_________|
```

- [Validation](validation)
- [Extraction](extraction)
- [Conform](conform)

#### Validation

Validation is the process of ensuring that an outgoing resource lives up to a pre-defined criteria; e.g. a model may be limited to a polycount, a pointcache may be required in a certain format etc.

#### Extraction

Extraction, or serialisation, is the process of converting data internal to a particular software into data that can persist on disk and ideally be used by other software; e.g. the Alembic data serialisation format.

#### Conform

Once extracted, the data needs to conform to the overall persistence of assets throughout an organisation. This, at the very least includes being positioned appropriately where assets of similar type or category is located. It may also mean transforming outcoming data into additional formats for interoperability with other software; e.g. a Maya binary may, once extracted, be transformed into Alembic, OBJ and FBX.