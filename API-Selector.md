```
               _____ 
              |     |
              |_____|
             /         
            /
  ________ /        _____ 
 |        |        |     |
 |        |--------|_____|
 |________|
            
             
               _____ 
              |     |
              |_____|

```


# Description

Collect data to be used during subsequent processing - validation, extraction and conform - into the [`Context`][context]. Any data collected here will be accessible by other plug-ins that come after it (see [[Processing Order|Process]] for more).

The goal of a selector is to minimise the interaction between subsequent plug-ins and a host, such as Maya. Let you selector parse your assets and provide validators with the information they need in order to make a proper evaluation of the validity of them.

[instance]: https://github.com/abstractfactory/pyblish/wiki/API-instance
[context]: https://github.com/abstractfactory/pyblish/wiki/API-context

<br>
<br>
<br>

# Example

```python
import pyblish.api


@pyblish.api.log  # Attach a log to the Selector, accessible as `self.log`
class MySelector(pyblish.api.Selector):
    """Document what is included during selection

    This may get picked up and displayed to users by a GUI.

    Attributes:
        families: Families supported by this validator 
        hosts: This tells Pyblish which applications to run this plugin in
        version: Pyblish uses semantic versioning
    """

    families = ['demo.output']
    hosts = ['maya', 'nuke']

    def process_context(self, context):
        # This creates an instance that is passed along
        # to validation, extraction and conform.
        instance = context.create_instance(name='MyInstance')

        # The contents of an instance is accessible to
        # Validator, Extractor and Conformer plug-ins.
        content = {'question': 42}
        instance.add(content)

        # Metadata is also accessible to them and is typically
        # used to govern publishing behaviour or to be directly
        # outputted to a augment a file in the form of database
        # entries or side-car files.
        instance.set_data('family', value='writeNodes')
```

