A validator determines whether or not an [[instance|API Instance]] is valid.

<br>
<br>
<br>

**Illustration**

```
  _______                                  _____
         |                                |
input    |------ is valid? ----- yes ---->|  output
  _______|           |                    |_____
     ^               |
     |               no
     |               |
     |_______________|
```

<br>
<br>
<br>

# Example

```python
import pyblish.api as pyblish


@pyblish.log
class MyValidator(pyblish.Validator):
    """Plug-in documentation goes here"""

    families = ["demo.output"]
    hosts = ["maya", "nuke"]

    def process_instance(self, instance):
        self.log.info('something')
```