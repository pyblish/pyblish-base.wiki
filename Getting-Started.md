Type or paste this into an empty file.

```python
import pyblish.api as pyblish

john = pyblish.Instance(name="John")
john.set_data('content', 'I am John')
```

We've now created John. John is an instance. An "instance" is the in-memory representation of a file; almost like the opposite of one.

Let's make sure John introduces himself.

```python
import pyblish.api as pyblish

john = pyblish.Instance(name="John")
john.set_data('content', 'I am John')

# Plug-in
class ValidateContent(pyblish.Validator):
    def process_instance(self, instance):
        if not 'John' in instance.data('content'):
            raise pyblish.ValidatorError("John didn't introduce himself")

ValidateContent().process_instance(john)
```

Unless an error was thrown, John did introduce himself.

### Make it more dynamic

Let's see how we could make this a little more dynamic.

```python
import pyblish.api as pyblish

john = pyblish.Instance(name="John")
john.set_data('content', 'I am %s' % john.data('name'))

# Plug-in
class ValidateContent(pyblish.Validator):
    def process_instance(self, instance):
        name = instance.data('name')
        if not name in instance.data('content'):
            raise pyblish.ValidatorError(
                "%s didn't introduce himself" % name)

ValidateContent().process_instance(john)
```

We'll use the name of John, the instance, as the qualifier for this validator. That way, we won't have to repeat ourselves.

### Get John from host

Pyblish is ultimately about getting data, good data, *out* of a particular application. This particular application is called "host". In this case, our host will be the Python interpreter and we'll use it to get **John** from a directory on disk.

```bash
$ mkdir MyProject
$ cd MyProject
$ touch John
```

In this empty directory there is only John. An empty file. This time, we'll get John from disk as opposed to creating him in Python. To do this, we need a "Context". A *context* contains one or more *instances*.

```python
import os
import pyblish.api as pyblish

context = pyblish.Context()

class SelectJohn(pyblish.Selector):
    def process_context(self, context):
        for item in os.listdir("/path/to/MyProject"):
            instance = pyblish.Instance(name=item, parent=context)
            instance.set_data('content', 'I am %s' % item)
```

> Note that we use `process_context()` here, as opposed to `process_instance()`

Let's add a friend.

```bash
$ touch Rose
```

When we process the context, both John and Rose are added to the "Context".

```python
SelectJohn().process_context(context)
print context
# [Instance('John'), Instance('Rose')]
```

Let's make sure they both introduce themselves.

```python
import os
import pyblish.api as pyblish

context = pyblish.Context()

class SelectJohn(pyblish.Selector):
    def process_context(self, context):
        for item in os.listdir("/path/to/MyProject"):
            instance = pyblish.Instance(name=item, parent=context)
            instance.set_data('content', 'I am %s' % instance.data('name'))

# Plug-in
class ValidateContent(pyblish.Validator):
    def process_instance(self, instance):
        name = instance.data('name')
        if not name in instance.data('content'):
            raise pyblish.ValidatorError("%s didn't introduce himself" % name)

SelectJohn().process_context(context)
```