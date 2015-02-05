```python
import pyblish.api


@pyblish.api.log  # Attach a log to the Selector, accessible as `self.log`
class MySelector(pyblish.api.Selector):
    """Document what problem your selector selects

    This may get picked up and displayed to users by a GUI.

    Attributes:
        families: Families supported by this validator 
        hosts: This tells Pyblish which applications to run this plugin in
        version: Pyblish uses semantic versioning
    """

    families = ['demo.output']
    hosts = ['maya', 'nuke']
    version = (0, 1, 0)

    def process_context(self, context):

        # This creates an instance to pass along to validation, extraction and conform.
        instance = context.create_instance(name='MyInstance')

        # This adds data to the instance to be used later.
        data = {'question': 42}
        instance.add(data)

        # This sets specific values on the instance
        instance.set_data('family', value='writeNodes')
```

[Semantic versioning](http://semver.org/)