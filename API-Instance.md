```bash
   ______                                    ________
  |      |\   o- Name                       /        \    o- Name
  |        |  o- Size                      /          \   o- Attributes
  |  File  |  o- Permissions              /  Instance  \  o- Author
  |        |  o- Modified date            \            /
  |________|                               \          /
       |                                    \________/
       |                                        |
 ______|______                            ______|______
|             |                          |             |
|             | o- e.g. Pixels           |             | o- e.g. Nodes
|    Data     | o- e.g. Vertices         |    Data     | o- e.g. Names
|             | o- e.g. 001010100        |             | o- e.g. Metadata
|_____________|                          |_____________|
```


<br>
<br>
<br>

# Description

Instances are a core component of Pyblish. To get a sense of what they are, think of **instances** as the inverse of **files**; i.e. when you load a file into an application, you get an *instance* of that file.

Thus, when constructing an `Instance`, there are two considations to make.

- What do you want to validate?
- What do you intend to persist on disk?

<br>
<br>
<br>

# Data

An instance may contain *children* and *data*. You can think of these as *data* versus *metadata*, where the data is what makes the instance what it is whereas metadata describes it.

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
instance.data["name"] = "My instance."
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