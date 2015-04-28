Available to [[Instance|API Instance]] and [[Context|API Context]] objects and used to pass data between library and plug-ins.

<br>
<br>
<br>

### Introduction

Data is primarily gathered during [[Selection|API Selector]] and used during subsequent plug-ins, such as [[Validation|API Validator]] and [[Extraction|API Extractor]]. Data can also be used as a means of messaging across plug-ins.

- See [[Tale of Three APIs]] for more information.

<br>
<br>
<br>

### Examples

```python
import pyblish.api as pyblish
context = pyblish.Context()
context.set_data("myData", "myValue")

instance = pyblish.Instance(name="MyInstance", parent=context)
instance.set_data("range", [0, 120])
instance.set_data("active", False)
```

Data of any type may be added, including complex objects.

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