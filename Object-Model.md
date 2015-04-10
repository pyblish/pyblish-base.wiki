## Domain language

| Name         | Description
|--------------|----------------
| *Plugin*     | Superclass to processing elements Selection, Validation, Extraction and Conform
| *Context*    | Container of zero or more Instances
| *Instance*   | Container of selected items and their respective configuration
| *Selection*  | Filter/distillation of data -> subset of data
| *Validation* | Filter/Test of content
| *Extraction* | In case of outgoing data, an extractor physically writes to persistent datastore
| *Conform*    | Final formatting of outgoing data.

## Instance

The name "instance" is borrowed from object-oriented programming and refers to an imported version of a physical resource, such as a model or rig, as persisted on disk. Once the asset has been imported, it is referred to as being an *instance* of that asset, much like you can create instances from a class.

```bash
# Comparison table

| Pyblish  | OOP        |
|----------|------------|
| Asset    | Class      |
| Instance | Instance   |
```

Each instance is a "live" or "active" representation of the original class, but with *state*. In OOP, the state is variables. Here, state is, similarly, data applied to the asset once it has been imported.

In Pyblish, the concept is turned on its head, and rather than starting out by developing the class, we start with an Instance and work towards an Asset. We create the instance within a host application, such as Autodesk Maya, and extract it onto disk. Once the extraction is complete, the Instance now has an equivalent Asset on disk.
