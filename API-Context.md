Context represents the world.

<br>
<br>
<br>

### Public Functions

| Output        | Method                                                      |
|--------------:|:------------------------------------------------------------|
|               | [[add|API Context.add]]([[Instance|API Instance]])
|               | [[remove|API Context.remove]]([[Instance|API Instance]])
|               | [[data|API .data]](key)
|           bool| [[has_data|API .has_data]](key)
|               | [[remove_data|API .remove_data]](key)
|               | [[set_data|API .set_data]](key, value)
|       Instance| [[create_instance|API Context.create_instance]](str)

<br>
<br>
<br>

### Description

The context encapsulates one or more [[instances|API Instance]] along with information about the current execution environment, such as the current user and time of day. Publishing is performed by iterating over the members of a context.

```python
# Psuedo-code
for plugin in plugins:
  for instance in context:
     plugin.process(instance)
```

<br>
<br>
<br>

### Examples

```python
# Creating a context
#
# The context is normally created for you by a user interface or
# through convenience functions, but can be helpful to manually
# create for debugging purposes.

import pyblish.api as pyblish
context = pyblish.Context()
```

```python
# Creating instances from a context
#
# Instances can be created directly or through a context. When
# created through a context, the context is automatically set
# as the parent of the newly created instance.

import pyblish.api as pyblish
context = pyblish.Context()
instanceA = context.create_instance(name="MyInstanceA")
instanceB = pyblish.Instance(name="MyInstanceA", parent=context)
```

```python
# Setting data on a context
# 
# Both Instance and Context inherit from AbstractEntity which
# provides the mechanism for modifying data.

import pyblish.api as pyblish
context = pyblish.Context()
data = context.data()
context.set_data(key="hostname", value="localhost")
assert context.has_data("hostname") is True
context.remove_data("hostname")
assert context.has_data("hostname") is False
```