Publish only deals with outgoing data. It doesn't bother with what happens afterwards, although you would typically position the data on a file-server and possibly trigger any events within your organisation.

```bash
 ________
|        |
|  HOST  |
|________|
     |
     | Information about instances
     | in the scene to be visualised.
     |
---- | ------------------------------------ Boundary start
 ____v____
|         |
| Publish |
|_________|
     |
     | Validated resources are extracted
     | and temporarily stored on the local
     | file-system.
     |
---- | ------------------------------------ Boundary end
 ____v______________
|                   |
| External pipeline |
|___________________|
     |
     | Positions, notifies subscribers
     | along with other pipeline processes.
     |
     v

```

#### Quality Assurance

The idea of publishing - in general - is typically deeply nested in surrounding production concerns. The idea with Publish - the software - is to try and isolate a very specific requirement that a can co-exist with external elements - Quality Assurance.

Starting from where a USER initiates a publish and ending where Publish stores the resulting information in a temporary location on the local file-system. At that point, an epidermic layer of the production process MAY kick in to organise the data, however that is outside the scope of Publish.

#### [Next: Requirements >>](requirements)