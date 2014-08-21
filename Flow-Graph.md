Based on previous terminology I'll exchange some names to make it easier to explain this workflow, and some extra definitions:

- **Filter**: a **Node**.
- **Instance**: a *collection of data of a single type* which I'll refer to as an **Attribute**.
- **Graph**: The overall scene/layout of a single publishing situation which the user can set up through the UI (or code) and save out to disk to reuse it throughout production.
- **GraphScene**: The Graph stored on disk.

###References
A good reference for how this could work can be seen in this [*coral pipeline demo*](https://vimeo.com/35151303), especially since it's used in a relatively similar context.

Whereas other node editors are good references for how the graph could behave, like compositing in Nuke/Fusion, the node editor in Maya/Houdini or ICE in softimage.

Also [*Depends*](http://www.dependsworkflow.net/) seems to make good use of a node graph.

###Workflow

To set up *Publish* for your new publishing situation you'll have to define the *Graph* that'll be run to *Select, Validate and Extract*. For example this could be a simplified situation:

| Graph |
| -------------- |
| **Selector**: Select Meshes |
| **Validator**: Check Meshes |
| **Extractor**: Export Meshes |

After testing the Graph we'll save it to disk and call it **modeling.json**. The next time we'll want to perform that series of *Selections, Validations and Extractions* we'll be able to open the graph and run it.
