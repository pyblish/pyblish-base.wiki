Resources pass through three stages; validation, extraction and conform.

```bash
 ________________            ____________            _________
|                |          |            |          |         |
|   Validation   | -------> | Extraction | -------> | Conform |
|________________|          |____________|          |_________|
```

- [Validation](validation)
- [Extraction](extraction)
- [Conform](conform)

#### Validation

Validation is the process of ensuring that an outgoing resource lives up to a pre-defined criteria; e.g. a model may be limited to a polycount, a pointcache may be required in a certain format etc.

#### Extraction

Extraction, or serialisation, is the process of converting data internal to a particular piece of software into data that can persist on disk and ideally be used by other software; e.g. the Alembic data serialisation format.

#### Conform

Once extracted, the data needs to conform to the overall persistence of assets throughout an organisation. This, at the very least includes being positioned appropriately where assets of similar type or category is located. It may also mean transforming outcoming data into additional formats for interoperability with other software; e.g. a Maya binary may, once extracted, be transformed into Alembic, OBJ and FBX.