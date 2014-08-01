![](https://dl.dropbox.com/s/6zpmsxhqirzt6to/extraction.png)

Extraction involves physically writing both resource and metadata to a publicly accessible location from a host application, so that it may be further processed by surrounding pipeline tools.

- [Identifying destination](#identifying-the-destination)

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
            140801_1823_1734.ma
            140801_1823_1734.mb
            140801_1823_1734.obj
        140801_1824_2516/
            140801_1824_2516.ma
            140801_1824_2516.mb
            140801_1824_2516.obj

```

#### [Next: Conform >>](conform)