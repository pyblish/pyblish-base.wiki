[[/images/extraction.png]]

Extraction involves physically writing both resource and metadata to a publicly accessible location from a host application, so that it may be further processed by surrounding pipeline tools.

**Resulting hierarchy**

```bash
workspace/
    scenes/
        ...
        scene_file_v082.ma
        scene_file_v083.ma
    published/
        ...
        140801_1823_1734/
            instance_name.ma
            instance_name.mb
            instance_name.obj
        140801_1824_2516/
            instance_name.ma
            instance_name.mb
            instance_name.obj

```

#### [[Next: Conform >>|conform]]