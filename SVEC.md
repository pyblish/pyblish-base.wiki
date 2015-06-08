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

..and constitutes a methodology for building plug-ins that favours low maintenance cost, flexibility and efficiency.

<br>
<br>
<br>

### Methodology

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

Some questions to ask yourself about whether or not your plug-ins follow the SVEC-methodology.

- No plug-in make modifications to its input (**1** point)
- No plug-in depend on another plug-in (**2** points)
- Selection is the only point at which data is *read* out-of-band (**3** points)
- Conform is the only point at which data is *written* out-of-band (**1** point)
- Validation does not depend on its environment (**2**)
- Extraction and Conform is the only point at which data is written (**2** points)
- Extraction is the only point at which data is serialised (**1** point)

| Points   | Result                 | Badge          
|:---------|:-----------------------|:---------------
| 0-2      | Not SVEC-compatible    | ![svec1][]  
| 3-5      | Some work is required  | ![svec2][]    
| 6-12     | SVEC-compatible        | ![svec3][]  

Attach a badge equivalent to your score along with your Pyblish package to let others know what to expect.

[svec1]: https://img.shields.io/badge/SVEC-incompatible-lightgrey.svg
[svec2]: https://img.shields.io/badge/SVEC-inconsistent-yellow.svg
[svec3]: https://img.shields.io/badge/SVEC-compatible-green.svg