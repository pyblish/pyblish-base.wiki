![](https://dl.dropbox.com/s/6zpmsxhqirzt6to/extraction.png)

[![][p1]](selection) ![][l1] [![][p2]](validation) ![][l2] [![][p3]](extraction) ![][l3] [![][p4]](conform)

[p1]: https://dl.dropbox.com/s/30ky2a3a1c7orhm/process_01.png
[l1]: https://dl.dropbox.com/s/u9em9khntilwdva/process_02.png
[p2]: https://dl.dropbox.com/s/ct9jluabls37jxe/process_03.png
[l2]: https://dl.dropbox.com/s/fezqg2dpgospigc/process_04.png
[p3]: https://dl.dropbox.com/s/12a7xtvwdsk5pwr/process_05.png
[l3]: https://dl.dropbox.com/s/cfjtlk2cr7himse/process_06.png
[p4]: https://dl.dropbox.com/s/rs6v9ponlfhljay/process_07.png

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