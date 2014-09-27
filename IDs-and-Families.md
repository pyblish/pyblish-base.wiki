Pyblish has two main components in play; Plug-ins and Instances.

### Families

[[/images/compatibility.png]]

For a plug-in to process a particular instance, Pyblish looks to their families. A plug-in may support multiple families, whereas an instance may only be of one particular family. Such as `model` when publishing geometry, or `animation` when publishing curves or point-caches. And plug-in compatible with either of these families will process the instance.

### Identifiers

[[/images/identifier.png]]

Similarly, for Pyblish to recognise an Instance from other nodes in your scene, each Instance needs something unique. And identifier. Such as the string `pyblish.instance`. When a node has been tagged with this identifier, Pyblish Selectors will be able to safely pick it up.

- More about Identifiers [here][id]

[id]: https://groups.google.com/forum/#!topic/pyblish/rNS7TFAHRtY