In Pyblish, there are three APIs that are of interest to you while developing plug-ins.

### The Good, the Bad and the Ugly

Not really, but rather:

1. [Library to Plug-in API (LAPI)](#library-to-plugin-api)
2. [Plug-in to Library API (PAPI)](#plug-in-to-library-api)
3. [Plug-in to Plug-in API (PPAPI)](#plug-in-to-plug-in-api)

#### Library to Plug-in API

[[/images/library-to-plugin-api.png]]

The Pyblish library itself carries an interface that is exposed to plug-ins. This is the interface you can use from within your plug-ins during development and includes things such as methods on each corresponding superclass, such as [commit][], to helper functions exposed globally, such as [format_filename][ff].

[ff]: http://api.pyblish.com/#format-filename
[commit]: http://api.pyblish.com/#pyblish.plugin.Extractor.commit

### Plug-in to Library API

[[/images/plugin-to-library-api.png]]

Conversely, each plug-in exposes certain attributes to the library. These are mainly attributes for identifying the plug-in, such as [which families][families] it supports and it's [main processing method][process].

[families]: http://api.pyblish.com/#pyblish.plugin.Validator.families
[process]: http://api.pyblish.com/#pyblish.plugin.Plugin.process_instance

### Plug-in to Plug-in API

[[/images/plugin-to-plugin-api.png]]

Finally, for plug-ins to coordinate with each other, they may pass data from one to another. It does this via the [data member][data]. Each stage, selection, validation, extraction and conform, may pass data from one to the next. One common example is for extraction to pass its output-path, called "commit_dir", on to conform that can then use this path to copy the files from its temporary location into its final destination.

Other data includes switches within the instance itself. For example, a Review family may include options for output resolution in pixels, or format such as whether to write a Quicktime or a plain png sequence.

[data]: http://api.pyblish.com/#pyblish.plugin.AbstractEntity.data