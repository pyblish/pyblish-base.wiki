```bash
# This page isn't ready yet for the public eye. Help us improve upon it!
```

- Partial pyblish
- Nested validators
- Project is pure-Python, but hosts may be of any language (due to ipc)

Output:

- Geometry
- Rig
- Image sequence
- Render scene
- Shader

##### Nested validators

Discard children when parent fails; for example, if a model doesn't have a shader, it isn't necessary to check whether the shader is blue.

##### Image sequences

Support the notion of publishing image sequences for review. An image sequence selection may co-exist with other selections, such as rigs or models, to facilitate for turntables and feature-previews of pyblished assets.

##### Overrides

When including hierarchy, allow for specialised attributes to override traversal to, for example, limit depth or breadth.

```bash
# Example
characters/
    Peter/
        geometry/
        debug/
           .attribute_exclude  # Debug directory, and all of its
                               # content will be excluded.
```