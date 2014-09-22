Now that we've got our foothold on the command-line, let's try to actually publish something.

We'll start by publishing without from the command-line, without a host. We'll use nothing but the bare-bone library of Pyblish in order to create a few plug-ins that will select some files from a directory and then validate that none of these files are above a certain size.

### Selecting files

Let's dig in. Copy-paste this into a new file.

```python
import os
import pyblish

class SelectFiles(pyblish.Selector):
    hosts = ['python']

    def process_context(self, context):
        # Create a designated instance for our tutorial.
        file_names = context.create_instance(name='FileNames')

        # Look for files within the current working directory.
        for file_name in os.getcwd():
            # Add each file to the instance.
            file_names.add(os.path.join(os.getcwd(), file_name))
```

Save it somewhere on your hard-drive. For the sake of this tutorial, I'll assume you've saved it here:

```bat
c:\my_plugins\select_files.py
```

> The name of this file is important, it must be prefixed with *"select_"*. 

### Validate files

For our next magic trick, we'll create a plug-in to take these files and look at their size.

```python
import os
import pyblish

class SelectFiles(pyblish.Selector):
    hosts = ['python']
    families = ['*']

    def process_instance(self, instance):
        for file_name in instance:
            stat = os.stat(file_name)
            size = stat.st_size
```

[works]: #how-it-works