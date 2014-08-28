Selection is the process of retrieving a (sub)set of data to operate the pyblish operation on.

### Creating a Selection
Creating a Selection is done by a stack of Selectors that perform alterations to the Selection in an ordered 
queue. For example one could order two Selectors after each other like so:

1. **ADD**: All files in folder X
2. **REMOVE**: Files starting with '.'


Or more related to a DCC (eg. *Maya*):

1. **ADD**: All meshes in scene
2. **REMOVE**: Hidden nodes from current selection.
3. **ADD**: All nodes with tagged as "force pyblish"

## Selection Type
It's hard to define a single type of Selection that fits all publishing situations and especially hard (if not impossible) to support multiple applications. Therefore we introduce a **type** of selection to be configured combined with proprietary Selectors.

The above exmaples would respectively be related to a *FileSelection* and a *MayaSelection*.
The user is free and encouraged to implement custom Selection types and Selectors when required (eg. to add support for another application).

### Adding a new Selection type
Creating a new type is the first step to introducing *pyblish* to a new application. The Selection type you'll define describes a singular way to how you want to access data throughout the validation and extraction components you create that go along with it.

All you need to do is inherit from Selection and define your type. The core functionality of a Selection class operates just like a [python set](https://docs.python.org/2/library/sets.html) (it's secretly a subclass of *set*!). We inherit from set because we consider the data to consist of uniquely identifyable resources.

    class MayaSelection(Selection):
        pass

Above is the most simple example of defining your own Selection Type.
But we can also extend some of its functionality. For example it's considered good practice in Maya to always work with longs paths of nodes. So we can enforce it in our type by overriding methods.

    class MayaSelection(Selection):
        def add(self, node):
            longName = maya.cmds.ls(node, long=True)[0]
            super(MayaSelection, self).add(longName)

## Selector
A Selector is a single component performing an alteration to the Selection, preferrably a small one so it fits nicely in a configurable queue of Selectors. With these small components an artist can drag 'n' drop specific automated selection behaviours that allow for very flexible (possibly complex) configurations.

> "It could be interesting at one point to allow a 'debug' mode for the Selector queue. So that once can backtrace to each step in the Queue what is in the Selection at that point. This way one can conveniently see if a Selector component is giving the expected outcome."

### Adding a new Selector component
Creating your own custom Selector is a relatively easy task. All you need to do is subclass from Selector and define the Selection type for it.

    class MayaObjectSetSelector(Selector):
        __selection__ = MayaSelection # The related Selection type class
        
        def process(self, selection):
            objectSets = maya.cmds.ls(type="objectSet", returnObjects=True)
            nodes = objectsFromObjectSets(objectsSets) # pseudo-code
            selection.update(nodes) # Add the nodes to the selection
            return selection

* Defining the Selection type ensures that this Selector component is only combined with Validators and Extract components that support this type.





