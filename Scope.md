![](http://img4.wikia.nocookie.net/__cb20130708103721/callofduty/images/thumb/f/f2/Sniper_scope_multiplayer_overlay_WaW.png/600px-Sniper_scope_multiplayer_overlay_WaW.png)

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
     | # and temporarily stored in a publicly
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

   1.create content     2.validate content     3.save files     4.organise files
|------------------->|--------------------->|---------------->|------------------>|
                     |__________________________________________|
                                       Publish

# Description

1. Publish isn't involved in creating content, but rather starts at the
   point at which data is about to hit the file-system.
2. It includes validations; i.e. quality assurance.
3. Publish completely replaces saving of publishable material
4. And finally, it gently overlaps into organising files as it does
   involve physically writing files to disk. However, there is no versioning
   or other higher-level business logic applied such as events or registrations
   with databases. Instead, an event/callback is triggered at which point
   you are expected to copy/move the files according to your needs.

# Example
            _
            |
            | Create content
            v
         __ # -----------------------------------------------------------
        |   |
        |   | Validate
        |   | # E.g. contains correct sets
        |   v
Publish |   # -----------------------------------------------------------
        |   |
        |   | Save files
        |   | # E.g. /workspace/published/140801_1458_1312
        |   |
        |   v
        |   # -----------------------------------------------------------
        |__ |
            | Organise files
            | # E.g. /project/spiderman/assets/Peter/published/v001
            |
            v
            _
```

#### [Next: Requirements >>](requirements)