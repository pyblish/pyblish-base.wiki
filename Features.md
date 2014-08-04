- Partial publish
- Nested validators
- Project is pure-Python, but hosts may be of any language (due to ipc)

### Nested validators

Discard children when parent fails; for example, if a model doesn't have a shader, it isn't necessary to check whether the shader is blue.