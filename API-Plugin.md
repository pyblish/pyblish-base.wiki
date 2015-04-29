Plug-ins are snippets of code, discovered at run-time and defines the behaviour of Pyblish.

| Source     | Added
|------------|---------
|[Link][]    | 0.1.6

[Link]: https://github.com/pyblish/pyblish/blob/6e9bfce6254ea56411af857afa49423a57f7b425/pyblish/plugin.py#L119

<br>
<br>
<br>

### Properties

| property                                       | type
|:-----------------------------------------------|:-----
| [[hosts|API Plugin.hosts]]                     | list        
| [[families|API Plugin.families]]               | list              
| [[version|API Plugin.version]]                 | tuple           
| [[order|API Plugin.order]]                     | float       
| [[optional|API Plugin.optional]]               | bool              
| [[requires|API Plugin.requires]]               | str      

<br>
<br>
<br>

### Public Functions

| Output        | Method                                                      |
|--------------:|:------------------------------------------------------------|
|               | [[process_instance|API Plugin.process_instance]]([[Instance|API Instance]])
|               | [[process_context|API Plugin.process_context]]([[Context|API Context]])
|               | [[repair_instance|API Plugin.repair_instance]]([[Instance|API Instance]])
|               | [[repair_context|API Plugin.repair_context]]([[Context|API Context]])

<br>
<br>
<br>
### Introduction

A plug-in represents an action to be performed on [[Instances|API Instance]] supported by any of it's [[families|API Plugin.families]].

<br>
<br>
<br>

### API

```yaml
hosts (list): Host support, e.g. ["maya"]
families (list): Family support, e.g. ["myFamily"]
name (str, optional): Printed name, may be used in graphical user interfaces
order (int, optional): Order in which this plug-in is processed.
optional (bool, optional): Whether or not plug-in can be skipped by the user.
```