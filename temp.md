```python
from PySide import QtCore

id = QtCore.QEvent.registerEventType()
type = QtCore.QEvent.Type(id)
event = QtCore.QEvent(type)
```