In Pyblish, there are three APIs that are of interest to you while developing plug-ins.

### The Good, the Bad and the Ugly

Not really, but rather:

1. [Library to Plug-in API (LAPI)](#library-to-plugin-api)
2. [Plug-in to Library API (PAPI)](#plug-in-to-library-api)
3. [Plug-in to Plug-in API (PPAPI)](#plug-in-to-plug-in-api)

#### Library to Plug-in API

[[/images/library-to-plugin-api.png]]

The Pyblish library itself carries an interface that is exposed to plug-ins. This is the interface you can use from within your plug-ins during development and includes things such as methods on each corresponding superclass, such as [Extractor.commit()][commit], to helper functions exposed globally, such as [pyblish.api.format_filename][ff].

[ff]: http://api.pyblish.com/#format-filename
[commit]: http://api.pyblish.com/#pyblish.plugin.Extractor.commit

### Plug-in to Library API

[[/images/plugin-to-library-api.png]]

Conversely, each plug-in exposes certain attributes to the library. These are mainly attributes for identifying the plug-in, such as [which families][families] it supports and it's [main processing method][process].

[families]: http://api.pyblish.com/#pyblish.plugin.Validator.families
[process]: http://api.pyblish.com/#pyblish.plugin.Plugin.process_instance

### Plug-in to Plug-in API

[[/images/plugin-to-plugin-api.png]]

Finally, for plug-ins to coordinate with each other, they may pass data from one to another. It does this via it's [data member][data]

[data]: http://api.pyblish.com/#pyblish.plugin.AbstractEntity.data