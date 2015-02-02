**Table of contents**

1. install pyblish (plain)
1. develop plug-in (selector and validator)
1. launch any app (maya)
1. import pyblish
1. register_plugin
1. publish, and see selected instances published.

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
