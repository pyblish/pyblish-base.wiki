Validation takes the form of Python modules, each with a common interface.

![](http://www.marketing-for-business.com/wp-content/uploads/2014/06/square-peg-round-hole.jpg)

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

### Architecture

Each validator MUST be a single file and MAY include one or more *fixes*