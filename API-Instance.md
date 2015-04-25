An instance is a *unit* of data.

<br>
<br>
<br>

# Description

Instances are a core component of Pyblish. To get a sense of what they are, think of **instances** as the inverse of **files**; i.e. when you load a file into an application, you get an *instance* of that file.

Thus, when constructing an `Instance`, simply ask yourself:

- *"What am I looking to store on disk?"*

<br>
<br>
<br>

# Data

An instance may contain *children* and *metadata*. You can think of children as the contents of an instance, similar to how bytes are the contents of a file, and *metadata* as additional information about an instance.

```
 Instance
 _______________________________
|  children           data      |
|  __   __         _        _   |
| |       |       /          \  |
| | child |      | key: value | |
| | child |      < key: value > |
| | child |      | key: value | |
| |__   __|       \_        _/  |
|______________________________ |

  .add(child)    .set_data(key, value)
```

<br>
<br>
<br>

# Examples

```python
import pyblish.api

instance = pyblish.api.Instance(name="MyInstance")
instance.set_data(key="name", value="My instance.")
instance.add("NodeName1")
instance.add(custom_object)
```

```python
# Creating an instance from a context automatically
# makes it a child of that context.

import pyblish.api

context = pyblish.api.Context()
instance_a = pyblish.api.Instance(name="MyInstanceA", parent=context)
instance_b = context.create_instance(name="MyInstanceB")
```

```python
# An example of Children and Data

import pyblish.api

instance = pyblish.api.Instance(name="Car")
instance.add("wheels")
instance.add("engine")

instance.set_data("owner", "John Doe")
instance.set_data("make", "Ford")
instance.set_data("miles", "123")
```

```python
# Custom objects

import pyblish.api

class MyCustomChild(object):
   def __init__(self, name):
      self.name = name

instance = pyblish.api.Instance(name="Car")
instance.add(MyCustomChild("wheels"))
instance.add(MyCustomChild("engine"))

MyCustomType = type("MyCustomType", (object,), {})

owner = MyCustomType()
owner.value = "John Doe"
make = MyCustomType()
make.value = "Ford"

instance.set_data("owner", owner)
instance.set_data("make", make)
instance.set_data("miles", "123")
```
<br>
<br>
<br>

# Origin

The word "instance" generally refers to "an occurence" of something. This *something* may occur multiple times, but it still refers to the same *something*.

Let's take an example.

```bash
# Copy & Paste                     |            # Hard Link
 _______        _______            |             _______        _______   
|      |\      |      |\           |            |      |\      |      |\  
|       |      |       |           |            |       |      |       |  
|   A   |      |   B   |           |            |   A   |      |   B   |  
|       |      |       |           |            |       |      |       |  
|_______|      |_______|           |            |_______|      |_______|  
    |              |               |                 \           /
    |              |               |                  \         / 
 ___|___        ___|___            |                   \_______/
|       |      |       |           |                   |       |
|   A   |      |   B   |           |                   |   A   |
|_______|      |_______|           |                   |_______|
```

Each file on your file-system refers to data in your disk. If you copy a file and paste it somewhere else, you end up with two files that refer to *two different sets of data*. This is because the copy you made of the file is also made of the data on disk.

You can confirm this by keeping an eye on the disk usage before and after you make the copy. It increases.

On the other hand, if you create what is known as a "hard link"* to this file, you will also end up with two files. But this time, the two different files will refer to *the same set of data*.

Thus, no matter how many hard links you make, you will never spend any more disk space that what is required to store the handle to the file (a few bytes at most).

In Pyblish, this concept is very much the same.

In fact, you can think of an `Instance` as the *inverse* of a file. When loading a file into an application, what you end up with is the *instance* of that file. No matter how many times you load the file, each *instance* will refer to the same file on disk.

* [Hard link](http://en.wikipedia.org/wiki/Hard_link)

<br>
<br>
<br>

# Workflow

An `Instance` represents a set of *unique* data that may be represented in multiple ways.

> The following are guidelines for how to make the most out of Pyblish and how to best align with surrounding tools and graphical user interfaces, but are at no point mandatory. Instances and their outputs are ultimately left at your discretion.

When working with instances, it can sometimes be difficult to decide whether to create one instance per extraction or allow for multiple extractions for any given instance.

For example, consider representing a set of geometry within your application. On disk, this geometry may be serialised into `obj`, `stl` or `abc` but they all represent the same geometry, the same *`Instance`*. On the other hand, consider representing a series of animated characters. Each character is animated differently and thus unique, being excellent candidates for an individual `Instance`.

### Multiple representations

When would you be interested in more than a single representation of data? Typically, this depends on how you would like to use this data. For example, in case of publishing a set of geometry for use further down your pipeline, it may be useful to also include a pixel representation, such as a thumbnail or turntable such that an artist may look at the serialised geometry without needing to launch a dedicated software.

In advanced scenarios, models may be represented as multiple formats, some software-bound and some not. To the author, the additional outputs formats go unnoticed, but to the TD they may come in handy in surrounding tools.

**Examples of various representations**


| Type      | Format | Description   | Example use
|-----------|--------|---------------|--------
| Animation | `ABC`  | Point-cache   | Final animation, proxy
|           | `OBJ`  | Single frame  | Preview and review
|           | `OBJ`  | Sequence      | Primitive pointcache, for accessibility in other software.
|           | `MOV`  | Turntable     | Preview and review
|           | `GIF`  | Turntable	 |
|           | `PNG`  | Thumbnail     |
|           | `JSON` | Metadata      |
|           | `YAML` | Metadata      |
| Rig       | `MA`   | Maya          |
|           | `PNG`  | Thumbnail     |
|           | `MOV`  | Turntable     |
|           | `JSON` | Metadata      |
|           | `YAML` | Metadata      |
| Model     | `MA`   | Maya          |
|           | `OBJ`  | Geometry      |
|           | `ABC`  | Geometry      |
|           | `3DS`  | Geometry      |
|           | `STL`  | Printable     |
|           | `OBJ`  | Geometry      |
|           | `OBJ`  | Proxy         |
|           | `JSON` | Metadata      |
|           | `YAML` | Metadata      |