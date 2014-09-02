[[/images/openmetadata-pyblish.png]]

Open Metadata is a decentralised, pure-Python metadata storage library. It enables Pyblish to store data other than binaries so as to allow for more flexible reuse and automation.

# The Problem

No asset is an island. Along with every export from any host, a number of data-points may naturally be associated. Such as whom made the export, at what time the export was made along with its intent. Additional data may also be extracted so as to eliminate dependencies from binaries - such as frame ranges, camera exposure and focal length and contained assets.

# Architecture

Integration take the form of Conform plugins. After each successfully extracted instance will get its associated data persisted onto disk along with the publish.