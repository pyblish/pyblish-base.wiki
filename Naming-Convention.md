For plug-ins to be made discoverable by Pyblish, you will need to follow a particular naming convention depending on the class of plug-in you create.

```yaml
Selector: select_*.py
Validator: validate_*.py
Extractor: extract_*.py
Conformer: conform_*.py
```

Where `*` is an arbitrary string.

> Example: `select_characters.py`, `validate_meshes.py`, `extract_polygons.py`

### Customise

To change the regular expression used in plug-in discovery, adjust the `config` member of the API.

```python
# Example
import pyblish.api
pyblish.api.config["selectors_regex"] = r'^collect_.*\\.py$'
pyblish.api.discover()
[<class 'collect_something.CollectSomething'>]
```