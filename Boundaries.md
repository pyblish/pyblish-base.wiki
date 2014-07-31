Publish only deals with outgoing data. It doesn't bother with what happens afterwards, although you would typically position the data on a file-server and possibly trigger any events within your organisation.

```bash
 __________________
|                  |
|  Create content  |
|__________________|
     |
     | # Content is created within a DCC application
     | # such as Autodesk Maya and ready for publication.
     |
---- | ------------------------------------ Boundary start
 ____v____
|         |
| Publish |
|_________|
     |
     | # Validated resources are extracted
     | # and temporarily stored locally;
     | # typically within bounds of the
     | # current working file.
     |
---- | ------------------------------------ Boundary end
 ____v______________
|                   |
| External pipeline |
|___________________|
     |
     | # The resulting path is passed on for
     | # external pipeline processes to pick
     | # up and continue the processing,
     | # typically registering the event and
     | # notifying subscribers.
     |
     v

```

#### Quality Assurance

The idea of *publishing* is typically deeply nested in surrounding production concerns. The idea with *Publish* is to try and isolate *one* concern that a can peacefully co-exist with external elements; i.e. Quality Assurance.

Starting from where the user initiates a publish and ending where Publish stores the resulting information in a temporary location on the local file-system. At that point, an epidermic layer of the production process may kick in to organise that information, however that is outside the scope of Publish.

#### [Next: Requirements >>](requirements)