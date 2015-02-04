### Validator structure

```python
import pyblish.api


class MyValidator(pyblish.api.Validator):
    """
    Document what problem your validator solves, and any requirements for it.
    """
    # read about families here; https://github.com/abstractfactory/pyblish/wiki/Family
    families = ['demo.output']
    # this tells Pyblish which applications to run this plugin in
    hosts = ['maya']
    # read about semantic versioning here; http://semver.org/
    version = (0, 1, 0)

    def process_instance(self, instance):
        """
        Document what this validator does when processing an instance.
        """
        # This makes you validator optional to the user.
        # This is usually only if you are using the Pyblish frontend
        # https://github.com/pyblish/pyblish-qml
        optional = True
```