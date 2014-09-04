# [[/images/maya-pyblish.png]]

Autodesk Maya is a content creation suite used in Film, Commercial, Games and Visualisation productions to name a few.

# The Problem

Content produced by one artist in Maya is often used as a starting-point for content produced by another artist. In a complex environment such as Maya, it's quite possible that faults hide within the output without the artist knowing about it. Typically, the one to find out about it is the next artist in line - a process known as "passing shit downstream".

With Pyblish, these faults can be caught and remedied before it has a chance to infect any other content and thus keep artists happy. Pyblish can:

1. Ensure that no faults are present in output.
1. Help artists position content where it belong within a pipeline.
1. Automate the way in which content is extracted from Maya.
1. Notify others of changes or updates to content via third-party integrations such as [[Asana|pyblish-for-asana]].

# Architecture

Maya could possibly utilise all of what Pyblish offers.

1. Selectors align studio conventions on data and metadata with the native Pyblish selection mechanism.
1. Validators provide facilities with means of ensuring that all output lives up to their given requirements.
1. Extractors strips artists of the burden of knowing in advance which formats to output with.
1. Finally, conform allows facilities to position content or otherwise merge Pyblish with surrounding pipeline requirements.

```python
class SelectObjectSet(Selector):
    families = ['model']
    hosts = ['maya']
    def process(self, context):
        for objset in cmds.ls('*.' + pyblish.config.identifier,
                              type='objectSet'):
            ...

class ValidateMeshHistory(Validator):
    ...

class ExtractAlembic(Extractor):
    ...

class ConformLocation(Conform):
    ...

```