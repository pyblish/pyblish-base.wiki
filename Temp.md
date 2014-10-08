```python
new_icon_path = os.path.join("z:\\",
                             self.project_name,
                             self.project_name + "_Characters",
                             "CharacterLoader",
                             "CharacterIcons",
                             pure_name + ".png")

triggered = lambda:self.open_folder_of_character(node)
openFolderAction = QtGui.QAction("Open folder containing Character",
                                 self, triggered=triggered)
```