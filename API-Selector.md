A selector creates [[instances|API Instance]].

[instance]: https://github.com/abstractfactory/pyblish/wiki/API-instance
[context]: https://github.com/abstractfactory/pyblish/wiki/API-context

<br>
<br>
<br>

# Example

```python
import pyblish.api as pyblish


@pyblish.log
class MySelector(pyblish.Selector):
    """Documentation goes here"""

    families = ["myFamily"]
    hosts = ["maya"]

    def process_context(self, context):
        instance = context.create_instance(name='MyInstance')
        instance.set_data('family', value='myFamily')
```

<br>
<br>
<br>

# Patterns

Selectors answer the question *"What kind of asset am I publishing?"* and there are a few different patterns to how this can be answered. Below is a collection of common styles.

- [[Locator Pattern]]
- [[Freelance Pattern]]
