### Validator structure

```python
import pyblish.api


class MyValidator(pyblish.api.Validator):
    """
    Document what problem your validator solves, and any requirements for it.
    """
    # read about families here;
    # https://github.com/abstractfactory/pyblish/wiki/Family
    families = ['demo.output']
    # this tells Pyblish which applications to run this plugin in
    hosts = ['maya', 'nuke']
    # read about semantic versioning here; http://semver.org/
    version = (0, 1, 0)

    def process_instance(self, instance):
        """
        Document what this validator does when processing an instance.
        Read more about what instances are here;
        https://github.com/abstractfactory/pyblish/wiki/API-Instance
        """
        # This makes you validator optional to the user.
        # This is usually only if you are using the Pyblish frontend
        # https://github.com/pyblish/pyblish-qml
        optional = True

        # This will print out information for users to see in the terminal
        self.log.info('something')

    def repair_instance(self, instance):
        """
        Document what this validator does when repairing an instance.
        This is called when the user decides to attempt auto-repairs
        on instances that failed the processing above.
        """
```