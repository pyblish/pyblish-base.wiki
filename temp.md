```python
from PyQt5 import QtWidgets
from PyQt5 import QtCore


class Handler(QtCore.QObject):
    """
    An event filter class for handling all logic
    related to actions in a part of our system
    """

    def eventFilter(self, obj, event):
        if event.type() == QtCore.QEvent.MouseButtonPress:
            print "Clicked: %s" % obj.text()
        return super(Handler, self).eventFilter(obj, event)


class Window(QtWidgets.QWidget):
    def __init__(self, *args, **kwargs):
        super(Window, self).__init__(*args, **kwargs)

        layout = QtWidgets.QHBoxLayout(self)
        layout.addWidget(QtWidgets.QPushButton("Hello 1"))
        layout.addWidget(QtWidgets.QPushButton("Hello 2"))
        layout.addWidget(QtWidgets.QPushButton("Hello 3"))


if __name__ == '__main__':
    import sys

    app = QtWidgets.QApplication(sys.argv)

    window = Window()
    window.show()

    # Example of installing event filter on a composed
    # child widget
    handler = Handler()
    for widget in QtWidgets.QApplication.allWidgets():
        if isinstance(widget, QtWidgets.QPushButton):
            print "Installing in %s" % widget
            widget.installEventFilter(handler)

    app.exec_()

```