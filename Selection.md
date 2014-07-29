The act of specifying what to publish.

Selection can take one of two forms; pre-emptive or interactive.

#### Pre-emptive selection

To pre-emptively select means to integrate options into INSTANCES prior to initiating the tool. The tool would then evaluate the options and MAY present the data to the user as a means of confirming what is about to be published, or augment the options with additional options and MAY allow the user to alter the pre-set options.

#### Interactive selection

Conversely; an interactive selection involves launching the tool and specifying what to publish from there.

#### Pros and cons

The benefits of the *interactive* approach is an encapsulated behaviour where all settings related to a publish is located within the UI; no special care is required within the scene and behaviour is simple to understand.

However, publishing is commonly a repeated process and it may be helpful to store settings from previous publishes so as to avoid repeating oneself. We could solve this by storing the settings in the UI, but then we would run the risk of having to clear out the settings when publishing different resources.

This could be solved with a *pre-emptive* selection. Here, we attach configuration upon instances directly. When running the publishing tool, it would retrieve options on a per-instance basis and thus remembering settings for each individual instance. An added side-effect is persistence across scenes, computers and artists. Artists otherwise unfamiliar with a scene could launch Publish and be presented with settings for each individual instance; assuring that his publish conforms to previous ones.

### Implementation

During PHASE1, we'll implement selection in Maya as an [objectSet](http://download.autodesk.com/global/docs/maya2013/en_us/Nodes/index.html) containing potential nodes to be published. During PHASE2, Publish should be able to add/remove contents of the objectSet via the UI. In PHASE3 we'll have a look at cross-compatibility between other software such as Nuke, Houdini, Mari and potentially Photoshop and ZBrush that doesn't natively support the notion of objectSets or custom properties.