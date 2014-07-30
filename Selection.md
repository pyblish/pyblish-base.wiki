![](https://raw.githubusercontent.com/abstractfactory/publish/master/images/selection.png)

Determining what to publish.

- [Types of selection](#types-of-selection)
 - [Pre-emptive selection](#pre-emptive-selection)
 - [Interactive selection](#interactive-selection)
- [Identification](#identification)

#### Pre-emptive selection

Selection can take one of two forms; *pre-emptive* or *interactive*.

To pre-emptively select means to select INSTANCES prior to running the tool. The tool would then evaluate the options and MAY present the data to the user as a means of confirming what is about to be published, or augment the options with additional options and MAY allow the user to alter the pre-set options.

#### Interactive selection

Conversely, an interactive selection involves launching the tool first and then specifying what to publish.

The benefits of the *interactive* approach is an encapsulated behaviour where all settings related to a publish is located within the UI; no special care is required within the scene and behaviour is simple to understand.

However, publishing is commonly a repeated process and it may be helpful to store settings from previous operations so as to avoid repeating oneself. We could solve this by storing the settings in the UI, but then we would run the risk of having to clear out the settings when publishing different resources, something that could additionally be solved by remembering selections within the UI and persistently store these settings; however, things are getting complicated.

This could be solved with a *pre-emptive* selection. Here, selection is made prior to running the tool. Options could then be associated with each INSTANCE individually, as opposed to the tool itself.

### Identification

How do we identify selected INSTANCES? The straightforward answer would be to simply look at the currently selected items in a scene; given the HOST supports a current selection. However, [REQ04](requirements) says that resources may be configurable prior to being published, so let's look at our options.

As per [REQ10](requirements), identifying selected INSTANCES must remain configurable. One method of identifying INSTANCES may be with the use of naming convention.

```bash
# A vertical bar denotes parent/child relationship
{id}|{asset}

# E.g.
/PublishGroup/Asset1
/PublishGroup/Asset2
```

Here, assets within the group `PublishGroup` have been selected for publishing. The tool could then depend on this convention.

A similar method of identifying selected INSTANCES may be a separate map.

```bash
# Dash denotes link
{MAP}-{ASSET}

# E.g.
/PublishSet/Asset1
/PublishSet/Asset2
```

In Autodesk Maya, maps may take the form of a [Selection Set][objectSet]. The Selection Set is capable of linking INSTANCES within a scene, without interrupting or relying on naming convention; a non-destructive link.

**Full example**

```bash
//Maya ASCII 2014 scene
//Name: test.ma
//Last modified: Wed, Jul 30, 2014 08:56:50 AM
requires maya "2014";
createNode transform -n "pCube1";
createNode mesh -n "pCubeShape1" -p "pCube1";
createNode polyCube -n "polyCube1";
createNode objectSet -n "PublishSet";
connectAttr "polyCube1.out" "pCubeShape1.i";
connectAttr "pCube1.iog" "PublishSet.dsm" -na;
connectAttr "pCubeShape1.iog" ":initialShadingGroup.dsm" -na;
connectAttr "defaultRenderLayer.msg" ":defaultRenderingList1.r" -na;
```

[objectSet]: http://download.autodesk.com/global/docs/maya2013/en_us/Nodes/index.html