Pyblish processes each publish in four separate steps.

```
 ___________       ____________       ____________       _________
|           |     |            |     |            |     |         |
| Selection |---->| Validation |---->| Extraction |---->| Conform |
|___________|     |____________|     |____________|     |_________|
```

`Selection` is the process of defining what within your workspace you wish to have published. For example, this could be 

Each step consists of zero or more [[Plugins|end-user-how-plugins-work]].