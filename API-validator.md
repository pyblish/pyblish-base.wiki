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

# Description

Determine whether or not an [`Instance`](api-instance) is valid.


<br>
<br>
<br>

# Example

```python
import pyblish.api


@pyblish.api.log  # Attach a log to the Validator, accessible as `self.log`
class MyValidator(pyblish.api.Validator):
    """Document what problem your validator solves

    This may get picked up and displayed to users by a GUI.

    Attributes:
        families: Families supported by this validator 
        hosts: This tells Pyblish which applications to run this plugin in
        optional: This makes you validator optional to the user when using a GUI
    """

    families = ['demo.output']
    hosts = ['maya', 'nuke']
    optional = True

    def process_instance(self, instance):
        """Document what this validator does when processing an instance"""
        # This will print out information for users to see in the terminal and GUI
        self.log.info('something')

    def repair_instance(self, instance):
        """Document what this validator does when repairing an instance.

        This is called when the user decides to attempt auto-repairs
        on instances that failed the processing above.

        """
```


**References**

- [Instances](https://github.com/abstractfactory/pyblish/wiki/API-Instance)
- [Pyblish GUI](https://github.com/pyblish/pyblish-qml)
- [Families](https://github.com/abstractfactory/pyblish/wiki/Family)
