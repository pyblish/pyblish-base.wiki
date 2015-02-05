This document is intended for beginners and those looking to get a ground-up understanding of what "publishing" means. 

# Overview

It will walk you through a series of examples using nothing but plain Python and Autodesk Maya.

<br>

**Table of contents**

- [Writing a validator](#writing-a-validator)
- [Validating something](#validating-something)

<br>
<br>
<br>

# Step 1/2 - Writing A Validator

Pyblish is about preventing *bad data* from leaving an artist's workspace. For it to do that, we need to tell it what "bad" actually means.

Open up the Maya Script Editor and type this in.

```python
def validate_naming_convention(name):
    if name[0] != name[0].upper():
        raise ValueError("\"%s\" did not start with "
                         "a capital letter" % name)
```

There. You and I have just decided that any name that *doesn't* start with a capital letter is *wrong*. Let's test this out to make sure that it does what we'd expect.

<br>

#### Test it out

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

The story begins at where data of one kind is about to be transformed into data of another kind. Somewhere in-between data entering and leaving a transformation, it can sometimes go bad and this is what we're here to prevent. 

Let's make some assumptions about what the data and transformation is.

```yaml
data in: A drawing
data out: A 3d model
transformer: You
```

<br>

#### Evaluating Our Environment

Let's have a look at what we've got to deal with.

```python
from maya import cmds

# ---------------------------------------------------------------
# What do we validate?
# ---------------------------------------------------------------

nodes_to_validate = list()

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

Next, we need to figure out what nodes we are interested in validating.

<br>

#### Setting Up A Construction Zone

How about, instead of validating *everything*, we only validate children of a parent called e.g. "MyAsset"?

```python
from maya import cmds

# ---------------------------------------------------------------
# What do we validate?
# ---------------------------------------------------------------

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

Now, everything we store within this parent will be validated.

<br>

#### Implementation

This should give us enough room to work, but before we move on, let's clean up our code by storing it in a few neatly named functions that we can easily call to validate our scene.

- [Implementation Snippet](https://gist.github.com/mottosso/f49608433e03413518e6)

Now we can call upon this function whenever we want to validate our scene. Let's try it out.

```python
>>> validate_and_report()
Scene is perfectly valid.
```

<br>

#### Creating A Mess

Now let's imagine that our input is a drawing of a cube and that our goal is to transform this 2d drawing into a 3d model.

We can achieve this by simply:

```python
from maya import cmds
cmds.createNode("transform", name="MyAsset")
cube, _ = cmds.polyCube()
cmds.parent(cube, "MyAsset")
```

Let's ensure that our work is still valid.

```python
>>> validate_and_report()
There were 0 invalid names in this scene!
	- "pCube1" did not start with a capital letter
```

Low and behold, the cube we made doesn't conform to our pre-defined standards of what is valid!