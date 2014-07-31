![](https://github.com/abstractfactory/publish/blob/master/images/validation.jpg)

Plug-in based validation system.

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