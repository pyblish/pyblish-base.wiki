This page provides a summary of what SVEC means, how and and where it's helpful to employ.

<br>
<br>
<br>

### Introduction

SVEC is short for..

- Selection
- Validation
- Extraction
- Conform

..and represents an architectural pattern for building plug-ins with Pyblish that favours low maintenance cost, flexibility and efficiency. The goal of which is to enable interoperabiloty beetween other stacks that also align to SVEC.

<br>
<br>
<br>

### Methodology

A SVEC-compatible stack assumes that publishes are idempotent and that published content is immutable. What does that mean? To be idempotent means that publishing once has the exact same effect as publishing twice. It means that publishing doesn't have any effect on subsequent publishes. The one exception to this rule is immutability. To be immutable means to never change. Which means that once content has been published, it is never modified in any way, such as overwriting it with more recent data. Because it can never be altered, it means that *new* data must be created each time a publish occurs, which is the exception to idempotency as publishing twice then means to output onto different locations.

SVEC consists of four stages of orthogonal responsibilities.

- **Selection**, also referred to as **Collection**, is about collecting information
- **Validation** is about validating this information
- **Extraction** serialises this information
- **Conform**, also know as **Integration**, then integrates the serialised information with the surrounding pipeline

Each stage runs after the other and hinges on the success of Validation; if Validation fails, nothing is written.

<br>
<br>
<br>

### Test Your Stack

See which one of these are true for you in order to determine whether or not your stack of plug-ins follow the SVEC-methodology.

- No plug-in make modifications to its input (**1** point)
- No plug-in depend on another plug-in (**2** points)
- Selection is the only point at which data is *read* out-of-band (**3** points)
- Conform is the only point at which data is *written* out-of-band (**2** points)
- All plug-ins are compatible with both Python 2 and 3 (**1** point)

| Points   | Result                 | Badge          
|:---------|:-----------------------|:---------------
| 0-2      | Not SVEC-compatible    | [![svec1][]](https://github.com/pyblish/pyblish/wiki/SVEC)
| 3-5      | Some work is required  | [![svec2][]](https://github.com/pyblish/pyblish/wiki/SVEC)
| 6-9      | SVEC-compatible        | [![svec3][]](https://github.com/pyblish/pyblish/wiki/SVEC)

Attach a badge equivalent to your score along with your Pyblish package to let others know what to expect.

[svec1]: https://img.shields.io/badge/SVEC-incompatible-lightgrey.svg
[svec2]: https://img.shields.io/badge/SVEC-inconsistent-yellow.svg
[svec3]: https://img.shields.io/badge/SVEC-compatible-green.svg