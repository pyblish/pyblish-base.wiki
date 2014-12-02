[[/images/requirements.png]]

High-level design requirements of Pyblish.

- [x] `REQ01` [RESOURCE MAY be validated][`REQ01`]
- [x] `REQ02` [POSITIONING MUST be configurable][`REQ02`]
- [x] `REQ03` [INSTANCE MAY be validated individually][`REQ03`]
- [x] `REQ04` [INSTANCE MAY be configured prior to being pyblished][`REQ04`]
- [x] `REQ05` [CONFORM MUST be configurable][`REQ05`]
- [x] `REQ06` [APP MUST run as separate process][`REQ06`]
- [x] `REQ07` [APP MUST run under Python 2.7][`REQ07`]
- [x] `REQ08` [APP MUST run under PyQt5.x][`REQ08`]
- [x] `REQ09` [APP MAY communicate with HOST via interprocess communication][`REQ09`]
- [x] `REQ10` [APP MUST support arbitrary sources of selection][`REQ10`]
- [x] `REQ11` [APP MAY be used as a command-line interface][`REQ11`]
- [x] `REQ12` [APP MAY be used as a Python library][`REQ12`]
- [x] `REQ13` [Working file MAY be partially pyblished.][`REQ13`]
- [x] `REQ14` [APP MUST be installable via pip][`REQ14`]
- [x] `REQ15` [Extraction must be configurable][`REQ15`]
- [x] `REQ16` [PLUGIN must be editable whilst host is running (hot-swapping)][`REQ16`]

For a description on specific words, see [Glossary](glossary)

[`REQ01`]: #req01
[`REQ02`]: #req02
[`REQ03`]: #req03
[`REQ04`]: #req04
[`REQ05`]: #req05
[`REQ06`]: #req06
[`REQ07`]: #req07
[`REQ08`]: #req08
[`REQ09`]: #req09
[`REQ10`]: #req10
[`REQ11`]: #req11
[`REQ12`]: #req12
[`REQ13`]: #req13
[`REQ14`]: #req14
[`REQ15`]: #req15
[`REQ16`]: #req16
[`REQ17`]: #req17

### `REQ01`

**Validation**

INSTANCES MAY pass through validations, prior to being extracted and conformed. A validation may be as simple as double-checking naming convention or ensuring normals point in the right direction. This is optional, but there MAY be an option to make it mandatory.

### `REQ02`

**Positioning**

Positioning means to move files from one location to another. Typically this means from the local file-system onto a shared resource. Positioning MUST be configurable in that it may facilitate multiple end-points; e.g. arbitrary absolute paths.

```bash
/home/user/.workspace/tmp_pyblish_maya_fd35fs31.ma -> /server/pyblished/Asset1.ma
```

### `REQ03`

**Selective validation**

USER may choose to validate individual instances on-demand. A typical use-case may be to validate only certain INSTANCES prior to being ready to pyblish a larger set of INSTANCES, so as to divide-and-conquer the number of steps needed to fix an entire scene.

### `REQ04`

**Instance configuration**

What and how to pyblish is determined prior to launching Pyblish. This is so that settings remain persistent across sessions and persist on a per-instance basis. The alternative to this approach is for the tool to remember settings.

### `REQ05`

**Conform**

Conform includes POSITIONING and TRANSFORMATION. Allow USER to configure where RESOURCES end up along with how to transform it.

### `REQ06`

**Inter-process communication**

One of the goals of Pyblish is to facilitate its use in a multitude of software, with as little customisation made per host as possible. That is why it will run in a separate process, communicating with hosts over TCP/IP using the ZeroMQ library.

See also [ZeroMQ](http://zeromq.org)

### `REQ07`

**Python 2.7**

Other versions may be supported as well, but this remains the only requirement as most, if not all, hosts ship with this version or one compatible with it.

### `REQ10`

**Sources of selection**

[Selection](selection) = determining what to pyblish and how to pyblish it. In the case of Autodesk Maya, selection may take the form of selection sets and attached attributes for identification of instances and configuration respectively. However the exact method of selecting and configuring instances MUST remain configurable.

```python
# Example
def select_via_sets():
    """Gather instances and configuration as:
    {
      'instance_name': {
          'attribute': 'value
      }
    }

    """
    
    from maya import cmds
    sets = cmds.ls('*.publishable', objectsOnly=True, type='objectSet')

    selection = dict()
    for set in sets:
        for instance in cmds.sets(set, q=True):
            if not instance in instances:
                selection[instance] = {}
            for attr in cmds.listAttr(instance, userDefined=True):
                selection[instance][attr] = cmds.getAttr(instance + "." + attr)

    return selection
```

### `REQ11`

**Command-line interface**

For batch, distribution or testing.

```bash
# Batch
$ pyblish my_working_file.ma
$ pyblish my_other_working_file.ma

# Distribution
$ send {'command': 'pyblish', 'path': '/path/to/my_working_file.ma'}

# Testing
$ pyblish my_working_file.ma --test
Result /pyblishes/140802_1134_4265
```

### `REQ12`

**Python Module**

```python
# Example
>>> selection = pyblish.parse_selection()
>>> valid = pyblish.validate(selection)
>>> if valid:
...     extracted = pyblish.extract(selection)
...     pyblish.conform(extracted)

# Convenience
>>> pyblish.pyblish()
```

### `REQ13`

**Partial pyblish**

In cases where a resource is ready for use but not complete, some contents of a working file may not yet be ready for public exposure but make sense to persist in a working file during development. The idea is to allow there to be a mess, at the Artists/TDs discretion, as long as the output is clean. The alternative is to enforce that a working file is clean prior to publishing, which may cause temporary files to be written out in the process as a means of keeping work-in-progress content in his scene.

### `REQ14`

**Pip**

```bash
# Example
$ pip install pyblish
```

### `REQ15`

**Configurable extraction**

Instances may be extracted from HOST under various formats; including images, geometry or arbitrary variables such as position or motion vector data.

For example, the user MUST be able to specify an extraction of geometry as a Maya scene file, or an animation in the Alembic format.

### `REQ16`

**Hot-swapping**

This works due to how the plugins are loaded via the `imp` module. It always reloads, even though it's already loaded as opposed to the standard import mechanism which only imports the first time.

#### [Next: Definition >>](definition)