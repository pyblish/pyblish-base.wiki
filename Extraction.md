![](https://camo.githubusercontent.com/58984dc3d7e1343bc9ea06513e0db15691682af9/68747470733a2f2f646c2e64726f70626f782e636f6d2f732f367a706d7378687169727a7436746f2f65787472616374696f6e2e706e67)

## Extraction

[![][p1]](selection) ![][line] [![][p2]](validation) ![][line] [![][p3]](extraction) ![][line] [![][p4]](conform)

[p1]: https://github.com/abstractfactory/publish/blob/master/images/process/process_01_off.png
[p2]: https://github.com/abstractfactory/publish/blob/master/images/process/process_03_off.png
[p3]: https://github.com/abstractfactory/publish/blob/master/images/process/process_05.png
[p4]: https://github.com/abstractfactory/publish/blob/master/images/process/process_07_off.png
[line]: https://github.com/abstractfactory/publish/blob/master/images/process/process_02.png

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
            140801_1823_1734.ma
            140801_1823_1734.mb
            140801_1823_1734.obj
        140801_1824_2516/
            140801_1824_2516.ma
            140801_1824_2516.mb
            140801_1824_2516.obj

```

#### [Next: Conform >>](conform)