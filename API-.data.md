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