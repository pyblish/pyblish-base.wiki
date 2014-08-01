The idea of *publishing* is typically deeply nested in surrounding production concerns. The idea with *Publish* is to try and isolate *one* concern that a can peacefully co-exist with external elements; i.e. Quality Assurance.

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
     | # and temporarily stored in a publicly;
     | # accessible location; typically within
     | # bounds of the current working file.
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

Seen from a different perspective, it may look something like this:


```bash
# This may be one way of looking at things.

   1.create content     2.save files     3.validate content     4.organise files
|------------------->|--------------->|---------------------->|------------------>|
                     |__________________________________________|
                                       Publish

# 1. Publish isn't involved in creating content, but rather starts at the
#    point at which data is about to hit the file-system.
#
# 2. Publish completely replaces saving of publishable material
#
# 3. It includes validations; i.e. quality assurange.
#
# 4. And finally, it gently overlaps into organising files as it does
#    involve physically writing files to disk. However, there is no versioning
#    or other higher-level business logic applied such as events or registrations
#    with databases. Instead, an event/callback is triggered at which point
#    you are expected to copy/move the files according to your needs.
```

#### [Next: Requirements >>](requirements)