Language, software and platform agnostic, feature film-strength quality assurance for content.

**Table of contents**

- [[Home]]
- [[What is publishing]]
- [[Getting Started|Getting Started with Pyblish]]
- [[Help]]

**Architecture**

- [[Plug-in system|plugin-system]]
- [[Tale of Three APIs]]

**[[Strategies]]**

- [[Locator Strategy]]
- [[Freelance Strategy]]
- [[Convoy Strategy]]

**More**

- [Chat](https://gitter.im/pyblish/pyblish)
- [[Contributing]]
- [[FAQ]]
- [[Glossary]]

**Community**

- [tech-artists.org][tech]
- [gamedev.net][gamedev]
- [python-inside-maya][python]

[Usergroup]: https://groups.google.com/forum/#!forum/pyblish
[python]: https://groups.google.com/forum/#!topic/python_inside_maya/mTnkhA7FFMs
[gamedev]: http://www.gamedev.net/topic/659366-pyblish-an-open-source-pipeline-tool
[tech]: http://tech-artists.org/forum/showthread.php?4874-Open-Source-Publishing-Development&p=25091#post25091

**[[API]]**

- [[AbstractEntity|API AbstractEntity]]
  - [[.data|API .data]]
  - [[.set_data|API .data]]
  - [[.has_data|API .data]]
  - [[.remove_data|API .data]]
- [[Context|API Context]]
  - [[.add|API Context.add]]
- [[Instance|API Instance]]
  - [[.add|API Instance.add]]
  - [[.context|API Instance.context]]
- [[Plugin|API Plugin]]
  - [[.hosts|API Plugin.hosts]]
  - [[.families|API Plugin.families]]
  - [[.order|API Plugin.order]]
  - [[.optional|API Plugin.optional]]
  - [[.requires|API Plugin.requires]]
  - [[.version|API Plugin.version]]
  - [[.process_context|API Plugin.process_context]]
  - [[.process_instance|API Plugin.process_instance]]
  - [[.repair_context|API Plugin.repair_context]]
  - [[.repair_instance|API Plugin.repair_instance]]
- [[Selector|API Selector]]
- [[Validator|API Validator]]
- [[Extractor|API Extractor]]
- [[Conformer|API Conformer]]
- [[discover|API discover]]
- [[plugin_paths|API plugin_paths]]
- [[registered_paths|API registered_paths]]
- [[configured_paths|API configured_paths]]
- [[environment_paths|API environment_paths]]
- [[register_plugin_path|API register_plugin_path]]
- [[deregister_plugin_path|API deregister_plugin_path]]
- [[deregister_all|API deregister_all]]
- [[plugins_by_family|API plugins_by_family]]
- [[plugins_by_host|API plugins_by_host]]
- [[instances_by_plugins|API instances_by_plugin]]
- [[current_host|API current_host]]
- [[sort|API sort]]
- [[config|API config]]
- [[log|API log]]