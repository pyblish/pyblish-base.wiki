# Overview

This document is intended for those new to publishing and would like to get a ground-up understanding of what "publishing" means. It will walk you through a series of examples using nothing but plain Python and Autodesk Maya, but applies equally well to any software.

<br>

**Table of contents**

- [Writing a validator](#writing-a-validator)
- [Validating something](#validating-something)

<br>
<br>
<br>

# Step 1/2 - Writing A Validator

Pyblish is about preventing *bad data* from leaving an artist's workspace. For it to do that, we need to tell it what "bad" actually means.

In your favourite text editor, type this in.

```python
def validate_naming_convention(name):
    if name[0] != name[0].upper():
        raise ValueError("\"%s\" did not start with "
                         "a capital letter" % name)
```

There. You and I have just decided that any name that *doesn't* start with a capital letter is *wrong*. Let's test this out to make sure that it does what we'd expect.

<br>

### Test it out

```python
validate_naming_convention("Good")
# So far, so good
validate_naming_convention("bad")
# ValueError: "bad" did not start with a capital letter
```

Just as we had expected, any name that doesn't start with a capital letter is out-right wrong!

<br>
<br>
<br>

# Step 2/2 - Validating Something

A validator is meant to look at a piece of *data* and determine whether or not it is *valid*. But where does this data come from, and why isn't it valid to begin with?

```python
 _____________            __________________             ____________ 
|             |          |                  |           |            |
|             |          |                  |           |            |
|  Good data  o---------->  Transformation  o----------->  Bad data  |
|             |          |                  |           |            |
|_____________|          |__________________|           |____________|
```

Somewhere in-between data entering and leaving a transformation, it went bad. This is what we're here to prevent. But what is the data?

Let's make some assumptions.

```yaml
data in: A drawing
transformer: You
data out: A 3d model
```

Let's launch Maya and open up the Script Editor.

```python
from maya import cmds

cmds.file(new=True, force=True)

# ---------------------------------------------------------------
# What do we validate?
# ---------------------------------------------------------------

nodes_to_validate = cmds.ls()

# ---------------------------------------------------------------
# How do we validate?
# ---------------------------------------------------------------

def validate_naming_convention(name):
    if name[0] != name[0].upper():
        raise ValueError("\"%s\" did not start with "
                         "a capital letter" % name)

# ---------------------------------------------------------------
# Do it.
# ---------------------------------------------------------------

exceptions = list()
for node in nodes_to_validate:
    try:
        validate_naming_convention(node)
    except Exception as e:
        exceptions.append(e)

print "There were %i invalid names in this scene!" % len(exceptions)
```

### There were 47 invalid names in this scene!

Woah! How can this be!? We haven't even gotten started making anything, and our scene is already a mess?!

Looks like we'll have to get a little more restrictive about what to validate; how about, instead of validating *everything*, we only validate children of a parent called e.g. "MyAsset"?

```python
from maya import cmds

cmds.file(new=True, force=True)

# ---------------------------------------------------------------
# What do we validate?
# ---------------------------------------------------------------

cmds.createNode("transform", name="MyAsset")
nodes_to_validate = cmds.listRelatives("MyAsset",
                                       type="transform",
                                       allDescendents=True) or list()

# ---------------------------------------------------------------
# How do we validate?
# ---------------------------------------------------------------

def validate_naming_convention(name):
    if name[0] != name[0].upper():
        raise ValueError("\"%s\" did not start with "
                         "a capital letter" % name)

# ---------------------------------------------------------------
# Do it.
# ---------------------------------------------------------------

exceptions = list()
for node in nodes_to_validate:
    try:
        validate_naming_convention(node)
    except Exception as e:
        exceptions.append(e)

print "There were %i invalid names in this scene!" % len(exceptions)
```

## There were 0 invalid names in this scene!

Now there's a number we can all enjoy! But, we haven't really talked about what we would *like* to validate.

<br>
<br>
<br>

# Validate Something 2