![](http://jbtransmission.in/images/products/G-3.jpg)

Resources pass through four stages; selection, validation, extraction and conform.

```bash
 ___________       ____________       ____________       _________
|           |     |            |     |            |     |         |
| Selection |---->| Validation |---->| Extraction |---->| Conform |
|___________|     |____________|     |____________|     |_________|
```

- [Selection](selection)
- [Validation](validation)
- [Extraction](extraction)
- [Conform](conform)

#### Selection

The act of determining what to publish. In Maya, this will be a matter of appending targets to an objectSet which will get interpreted by Publish upon launch.

#### Validation

Validation is the process of ensuring that an outgoing resource lives up to a pre-defined criteria; e.g. a model may be limited to a polycount, a pointcache may be required in a certain format etc.

#### Extraction

Extraction, or serialisation, is the process of converting data internal to a particular piece of software into data that can persist on disk and ideally be used by other software; e.g. the Alembic data serialisation format.

```bash
# Example output
/
  tmp/
    # <prefix>_<date>_<uid>.<suffix>
    output_maya_marcus_140729_f03g4310c.ma
```

**Note**

Extraction differ based on which output is being published; e.g. for a character setup, a Maya ASCII file may be exported - caches and playblasts on the other hand may produce sequences of files, the result of which may be a folder as opposed to a single file.

**See also [Classes](classes)**

#### Conform

Once extracted, the data needs to conform to the overall persistence of assets throughout an organisation. This, at the very least includes being positioned appropriately where assets of similar type or category is located. It may also mean transforming outgoing data into additional formats for interoperability with other software; e.g. a Maya binary may, once extracted, be transformed into Alembic, OBJ and a playable image sequence for review.

```bash
# Example output
/
  public/
    MyAsset/
      v001/
        maya/
          v001.ma
          v001.mb
        houdini/
          v001.bgeo
        obj/
          v001.obj
        alembic/
          v001.abc
        playblast/
          v001/
            v001_0001.png
            v001_0002.png
            ...
```

### UML

The process may look something like this.

![](https://dl.dropbox.com/s/t5fxeqwaz7afxcr/uml_process.png)

Whereas the majority of the process is dependent on each individual HOST.

![](https://dl.dropbox.com/s/f2jze1xna0rva3a/uml_separation.png)

#### [Next: Contributing >>](contributing)