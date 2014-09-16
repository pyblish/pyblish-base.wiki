Current End-User Features:

- [Software Agnostic](#Software-Agnostic)
- [Standalone Support](#Standalone-Support)
- [Partial Publishing](#Partial-Publishing)
- [Bi-directional Publishing](#Bi-directiona- Publishing)
- [Detailed Error Summary](#Detailed-Error-Summary)
- [Quick Publish](#Quick-Publish)
- [Per Process Plugins](#Per-Process-Plugins)
- [Per User/Organisation Plugins](#Per-User/Organisation-Plugins)
- [Per Environment Plugins](#Per-Environment-Plugins)

Planned End-User Features:

- [Background Publishing](#Background-Publishing)
- [Command-line Support](#command-line-support)
- [Distributed Publishing](#Distributed-Publishing)
- [Concurrent/Multiprocessor Publishing](#Concurrent-Multiprocessor Publishing)
- [Scheduled Validation](#Scheduled-Validation)
- [Optional Plugins](#Optional-Plugins)
- [Override Plugins](#Override-Plugins)
- [Nested Plugins](#Nested-Plugins)
- [Repair](#Repair)
- [WIP Validation](#WIP-Validation)
- [Comments](#Comments)

Current Developer Features:

- [Killer Documentation](#Killer-Documentation)
- [Standard PEP08](#Standard-PEP08)
- [Native Python 2.6 - 2.7](#Native-Python-2.6-2.7)
- [LGPLv3](#LGPLv3)
- [Extensible](#Extensible)
- [Plug-in based](#Plug-in-based)
- [Hot Swapping](#Hot-Swapping)

### Software Agnostic

Runs with any software that supports any of the following languages.

C, PHP, Python, Lua, and Haxe, C++, C#, CL, Delphi, Erlang, F#, Felix, Haskell, Java, Objective-C, Ruby, Ada, Basic, Clojure, Go, Haxe, Node.js, ooc, Perl, or Scala.

This includes Autodesk Maya, 3ds, Houdini, Softimage, Nuke, Photoshop, Zbrush

### Standalone Support

Run Pyblish without host, perform publishing on plain files and folders or register human events with central databases.

### Background Publishing

Run publishing in the background, so that you can continue working.

### Distributed Publishing

Send your publish onto the farm, leaving your workstation free for duty.

### Concurrent Publishing

Run supported plugins concurrently, speeding up the overall time it takes to perform a publish.

### Partial Publishing

Publish only part of your working file, in cases where you have items used during development (fixtures) that isn't meant for sharing with others.

### Scheduled Validation

Schedule validation at a customisable time-increment and have Pyblish notify you when any errors are introduced.

### Bi-Directional Publishing

Publish both outgoing and incoming content, opening up doors  for shot-building and scene loaders.

### Optional Plugins

Tag some plugins as optional, allowing the user to bypass these at will. 

### Override Plugins

Upon being granted access by a higher authority, bypass any plugin at run-time.

### Nested Plugins

Create hierarchies for plugins so as to cancel children upon parent failure. E.g. validating shader color can safely be skipped if it turns out the shader doesn't exist to begin with.

### Repair

Implement counter-measures in your validators to automatically repair any errors found.

### Detailed Error Summary

It's important for users to receive as much information about why content is invalid, and that's exactly what they're getting.

### WIP Validation

Run validation upon your scene at any time to find out what you have left to do before your content is valid.

### Quick Publish

Options are optional and once set-up doesn't need to be re-set and can merely be re-used for the next publish; reducing a publishing operation into a single command.

### Comments

Add comments to your publish, persisted by a backend of your choice (such as Shotgun, FTrack, Open Metadata or Asana)

### Per process plugins

Available plugins can b exposed on per-process basis, so that your initial instance of Maya discovers one set of plugins, while the other doesn't.

### Per user/organisation plugins

Configure available plugins on a perusers/organisations basis.

### Per environment plugins

Configure available plugins via your environment, facilitating bootstrappers/wrappers in picking up plugins based on e.g. project/shot/level.

### Killer Documentation

Without documentation, source code is legacy before it hits its release date.

### Standard PEP08

Many libraries out there flux on their conformity to PEP08. Pyblish is built using the pyflakes linter and follows PEP08 rigorously.

### Native Python 2.6 - 2.7

For hosts that supports Python 2.6 or 2.7, integration is effortless.

### LGPLv3

Which means its free and open source, allowing you to use it in your own products.

### Extensible

Pyblish extends itself via the same conventions used when you extend upon it.

### Plug-in Based

Write your own processing on outgoing or incoming content.

### Plugin Hot Swapping

Update plugins without restarting your host

### Command-line Support

Run Pyblish from your command-line, publishing assets without opening a host.