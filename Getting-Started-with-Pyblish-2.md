This document will provide you with an introduction to Pyblish and how to get started using it.

<br>
<br>
<br>

### Introduction

Pyblish is a publishing framework designed to reduce the amount of error being passed amongst artists. It works by taking a number of custom Python scripts that you, the developer, write and runs them in the order that you specify. It then provides you with information about how it went, with the added advantage of allowing them, the artists, to quickly rectify any errors via the context-sensitive information that you provide.

By context sensitive, I mean problems that relate to what an artist is currently doing and where it is done. Such as working on a subset of a particular development project, for example the look and feel of a particular character in the feature film production of Spiderman.

<br>
<br>
<br>

### Show me the code

Enough talk, this is what it looks like.

```python
import pyblish.api

class ValidateSpidermanColor(pyblish.api.Plugin):
  def process(self, asset):
    assert asset.data("color") == "red", "%s should be red!" % asset
```

In which case the "asset" - a term I will cover shortly - Spiderman, is considered "valid" if he is red and "invalid" otherwise. An invalid asset will appear as "failed" in the Pyblish graphical user interface, with an error message such as..

> `"Spiderman should be red!"`

..provided to the artist attempting to publish, clearly indicating what needs to be done in order to actually publish and thus *share* his work with another artist.

<br>
<br>
<br>

### An example

To get started, let's forget about Spiderman and focus just on the framework itself. How does it work? How can you express the complex requirements of your pipeline? This last question is perhaps the most daunting and rightfully so; because requirements change.

Pyblish implements several tactics to help you alleviate some of this burden. Primarily in the form of dynamically discoverable Python scripts, known collectively as "plug-ins". Plug-ins are "registered" by you according to your changing environment and need. For example, you may have some requirements during one project, but not during another. Other still may be shared amongst many projects.

This is why Pyblish is known as a *plug-in based framework*. It means that everything it does it does via plug-ins and plug-ins are ultimately written by you. This is the second tactic provided by Pyblish. Which is to provide you with the power to express whichever requirements you may have (and they do vary significantly)whilst still providing a uniform processing framework - because of which, tools can be built, and have been built, that operate on the few assumptions it makes such as it's graphical user interface(s), web applications for data visualisation and automated documentation - to bind them together and ultimately distribute and *share* them.

Shareability. This is the third tactic. By allowing you to harness the expertise and knowledge of other developers, it effectively multiplies your development efforts while at the same time providing you with an infinitely large user-base upon which to stress test and iron out your pipeline definitions.

- By sharing your work, you gain an immediate advantage in terms of feedback and contribution towards your goal.
- By using the work of others, you gain the collective history and use of its development process and prior feedback.

Given that Pyblish is cross-platform and works with any software package, including standalone and via the terminal, this ultimately provides you with a library in which to refine and express your requirements.

Reuse. The fourth tactic. It means that plug-ins you write specifically for one project, for one software package can easily be generalised to fit two projects. Two software packages. And eventually, any project, package and platform.