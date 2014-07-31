![](https://github.com/abstractfactory/publish/blob/master/images/validation.jpg)

Validation takes the form of Python modules, each with a common interface.

**example_validator.py**

```python
def validate_asset(path):
    assert path.endswith('_AST')
    assert len(cmds.ls(path) == 1
    assert cmds.nodeType(path) == 'transform'
```

A return value of None represents success, whereas any exception raised represents failure.

### Failure

Failures may be responded to by either retrying or fixing. Fixes may accommodate each validator and MUST conform to a common interface.

```python
def fix_asset(path):
    if not path.endswith('_AST'):
        cmds.rename(path, path + "_AST")
    ...
```

### Interface

Validators and fixers are located within a PYTHONPATH, accessible by Maya at run-time. Each conform to a given namespace:

```bash
# Where <type> may be either "validate" or "fix"
# and <subject> is a unique identifier for the
# topic validated.
<type>_<subject>
```

### A plug-in based system

```bash
# Validations stored in a centrally
# accessible location.
validations/
  # Each validation is separated into a corresponding
  # class, each class representing a particular
  # group of validations.
  classes/
     model/
         ...
     animRig/
         ...
     animation/
         ...
     pointcache/
         # Point-caches have separate
         # validations than e.g. models.
         validate_range.py
         validate_preroll.py
```

#### Run-time lookup

Each validation is looked up by CLASS. Each class represents a category for which validations should be run. For example, models typically require an identical set of validations and the same is true for animations, point-caches and so on.

INSTANCES coming out of HOST are tagged with a CLASS, such as "model". When INSTANCE is validated, its corresponding validations are looked up at run-time so as to facilitate validations at arbitrary locations within your code-base.