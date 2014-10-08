Instances may contain data that affect the operation of a plug-in, similar to how the arguments of a function or method affects it's operation.

```python
>>> extract_review(width=500, height=256)
```

These arguments may be documented in the docstring of a plug-in, similar to regular classes.

```python
class ExtractReview(Extractor):
    """Extract as image-sequence (png)

    Arguments:
        startFrame (float): Start frame of output
        endFrame (float): End frame of output
        width (int): Width of output in pixels
```

Sphinx will then pick this up and produce conveniently formatted documentation, our tools may then also use this information in the GUIs for users to know how to control their publishes.