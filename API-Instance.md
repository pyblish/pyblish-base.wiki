An instance is a *unit* of data.

| Source     | Added
|------------|---------
|[Link][]    | 0.1.6

Inherits [[AbstractEntity|API AbstractEntity]]

[Link]: https://github.com/pyblish/pyblish/blob/6e9bfce6254ea56411af857afa49423a57f7b425/pyblish/plugin.py#L572

<br>
<br>
<br>

### Properties

| Output                           | Property                                       |
|---------------------------------:|:-----------------------------------------------|
| [[Context|API Context]] | [[context|API Instance.context]]

<br>
<br>
<br>

### Public Functions

| Output        | Method                                                      |
|--------------:|:------------------------------------------------------------|
|               | [[add|API Instance.add]](object)
|               | [[remove|API Instance.remove]](object)

4 functions inherited from [[AbstractEntity|API AbstractEntity]]

<br>
<br>
<br>

### Description

Instances are a core component of Pyblish. To get a sense of what they are, think of **instances** as the inverse of **files**; i.e. when you load a file into an application, you get an *instance* of that file.

Thus, when constructing an `Instance`, simply ask yourself:

- *"What am I looking to store on disk?"*

<br>
<br>
<br>

### Content and Metacontent

An instance may contain both *content* and *metacontent*.

You can think of the contents of an instance like how bytes are the contents of a file, whereas metacontent represents additional information about an instance, such as author and time last modified.

```
 Instance
 _______________________________
|  content         metacontent  |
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

### Examples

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

<br>
<br>
<br>

### Origin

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

### Workflow

An `Instance` represents a set of *unique* data that may be represented in multiple ways.

> The following are guidelines for how to make the most out of Pyblish and how to best align with surrounding tools and graphical user interfaces, but are at no point mandatory. Instances and their outputs are ultimately left at your discretion.

When working with instances, it can sometimes be difficult to decide whether to create one instance per extraction or allow for multiple extractions for any given instance.

For example, consider representing a set of geometry within your application. On disk, this geometry may be serialised into `obj`, `stl` or `abc` but they all represent the same geometry, the same *`Instance`*. On the other hand, consider representing a series of animated characters. Each character is animated differently and thus unique, being excellent candidates for an individual `Instance`.

#### Multiple representations

When would you be interested in more than a single representation of data? Typically, this depends on how you would like to use this data. For example, in case of publishing a set of geometry for use further down your pipeline, it may be useful to also include a pixel representation, such as a thumbnail or turntable such that an artist may look at the serialised geometry without needing to launch a dedicated software.

In advanced scenarios, models may be represented as multiple formats, some software-bound and some not. To the author, the additional outputs formats go unnoticed, but to the TD they may come in handy in surrounding tools.

**Examples of various representations**

| Type      | Format            | Description   | Example use
|-----------|-------------------|---------------|--------
|*Animation*| **abc, obj**      | Point-cache   | Final animation or low-resolution proxy
|           | **obj**           | Single frame  | Preview as thumbnail in graphical asset loaders
|           | **mov, gif**      | Turntable     | Human friendly preview and review
|           | **png**           | Thumbnail     | For web browsers and thumbnails
|           | **json, yaml**    | Metadata      | For pipeline consumption
|*Rig*      | **ma**            | Maya          | Native format
|           | **mov**           | Turntable     | 
|*Model*    | **ma**            | Maya          | Native format
|           | **obj, lwo, 3ds** | Geometry      | Software support coverage
|           | **abc**           | Geometry      | Additional metadata
