I'm roughing out a tutorial for the absolute beginner, but it struck me that before we can get to a "Hello World"-style example, we must first explain what an `Instance` and `Selection` is.

**Ideal table of contents**

1. `pip install pyblish`
1. Develop plug-in (validator)
1. Launch any app (maya)
1. `import pyblish`
1. Register plugin
1. Publish

**Actual table of contents**

1. install pyblish (plain)
1. explain instance
1. explain selection
1. develop plug-in (selector and validator)
1. save plugin
1. explain discovery and plug-in naming convention
1. register plug-in path
1. launch any app (maya)
1. import pyblish
1. publish, and see validator in action.

Here's where I need your help. How can we reach the ideal table of contents for a beginner-tutorial?

### Problem

We must explain selection and instances, before being able to make a simple validation.

##### Solution 1

Default to ALL when no selectors are present?

> This can be problematic when a user wishes to try the basic tutorial again, but has left a number of unused selectors lying around and thus wonder why the tutorial is no longer working.

##### Solution 2

Default to ALL when no instances are found?

> This can be problematic, as it's possible for advanced users to also not find any instances, which may make it look like it's acting on it's own.

##### Solution 3

Include default selector?

> We still need to explain what instances are, and which convention do we follow? No matter how we select, it may give a negative impression on someone who expects selection to work differently, or who don't think in terms of settings-per-asset?
