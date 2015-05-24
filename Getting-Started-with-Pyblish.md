Below you'll find a collection of links to help you get started using Pyblish.

<br>
<br>
<br>

### Introduction

Pyblish is a plug-in oriented automation framework. This means that everything it does it does through plug-ins, and plug-ins are implemented by you. It's a *framework* because all it does is run your plug-ins. It's a *useful* framework because it does it in such a way that it makes sense to both you as a developer and to the artists using them.

<br>
<br>
<br>

### Technical

Developing with Pyblish involves subclassing a single class divided into four logical variations with best practices. Each subclass is referred to as a plug-in.

**Selection** - this is where data is gathered from your current environment, data that is to be processed by subsequent plug-ins. **Validation** is where the data gathered during Selection is tested for correctness. If Validation passes, the next series of plug-ins are run. **Extraction** is the serialisation of the data gathered during Selection takes place. It is responsible for converting the selected data into files on disk, in preparation for the final step. **Conform** is where the serialised data is integrated into your pipeline, which may include positioning the files relative other files of similar type, such as geometry or animation, so as to facilitate subsequent tools such as content browsers and notification systems.

<br>
<br>
<br>

### Documentation

If you are new to publishing, feel free to browse through some introductory material in the [Pyblish Guide](http://www.pyblish.com/guide), otherwise you are welcome to pick from one of these getting started guides.

**I am new to Pyblish**

- [[Abstract]]
- [The Guide](http://www.pyblish.com/guide)

**I am familiar with Pyblish**

- [[Quickstart 1]]
- [[Quickstart 2]]