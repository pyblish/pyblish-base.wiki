[[/images/openmetadata-pyblish.png]]

Open Metadata is a decentralised, pure-Python metadata storage library. It enables Pyblish to store data other than binaries so as to allow for more flexible reuse and automation.

# The Problem

No asset is an island. Along with every publish, a number of data-points may be naturally associated. Such as whom made the publish, at what time the publish was made along with its intent in the form of a comment. 

Additional data may also be extracted so as to eliminate dependencies from binaries - such as frame ranges, camera exposure, transformation, and focal length and contained assets within the scene.

# Architecture

Integration takes the form of Conform plugins. After each successfully extracted instance will get its associated data persisted onto disk along with the publish.