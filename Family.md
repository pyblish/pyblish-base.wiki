All instances belong to a family and it's family determines which plug-ins it is processed by. 

For example, a Character Model may be of family `characterModel`, thus any plug-in with support for `characterModel` will process this instance. Conversely, plug-ins without support for `characterModel` will *not* process the instance; e.g. the `pinkShader` family.

An instance is always of either 0 or 1 family, but a plug-in may support 0, 1, many or all families.

[[/images/families.gif]]

> In this illustration, a plug-in supports no family at first, but adds support for the **Red** family, followed by the **Green** and then **Blue**.

