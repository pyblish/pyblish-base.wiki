Selection is the process of retrieving a (sub)set of data to operate the publish operation on.

### Creating a Selection
Creating a Selection is done by a stack of Selectors that perform alterations to the Selection in an ordered 
queue. For example one could order two Selectors after each other like so:

1. **ADD**: All files in folder X
2. **REMOVE**: Files starting with '.'


Or more related to a DCC (like Maya):

1. **ADD**: All meshes in scene
2. **REMOVE**: Hidden nodes from current selection.
3. **ADD**: All nodes with tagged as "force publish"

### Type of Selection
It's hard to define a single type of Selection that fits all publishing situations and especially hard (if not impossible) to support multiple applications. Therefore we introduce a **type** of selection to be configured combined with proprietary Selectors.

The above exmaples would respectively be related to a *FileSelection* and a *MayaSelection*.
The user is free and encouraged to implement custom Selection types and Selectors when required (eg. to add support for another application).

### Selectors
A Selector is a single component performing an alteration to the Selection, preferrably a small one so it fits nicely in a configurable queue of Selectors. With these small components an artist can drag 'n' drop specific automated selection behaviours that allow for very flexible (possibly complex) configurations.

> "It could be interesting at one point to allow a 'debug' mode for the Selector queue. So that once can backtrace to each step in the Queue what is in the Selection at that point. This way one can conveniently see if a Selector component is giving the expected outcome."