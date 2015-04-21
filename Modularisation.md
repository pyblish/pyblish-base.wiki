Pyblish consists of a core library along with a number of additional libraries that together adds to its overall potential.

<br>
<br>
<br>

# Introduction

Each individual library adds unique functionality that is designed in such a way that you may choose to include only what you need, and to facilitate independent development such that developers only work with what they actually need. 

Libraries include [graphical user interfaces][qml], integrations with a number of host applications such [Autodesk Maya][maya] and [The Foundry Nuke][nuke], web applications such as [Event][] and [Docks][] for monitoring publishing in real-time and visualising documentation, extension libraries such as [Napoleon][] and [Magenta][], third-party extensions like the [Bumpybox plug-ins][bumpybox] and [Caoz UI][caoz] and with more on the way.

<br>

> Note that all additional libraries are optional and that Pyblish runs fine standalone.

<br>

**See also**

- [Pyblish Event][event]
- [Pyblish Docks][docks]
- [Pyblish for Maya][maya]
- [Pyblish for Nuke][nuke]
- [Pyblish QML][qml]
- [Pyblish Napoleon][napoleon]
- [Pyblish Magenta][magenta]
- [Pyblish Bumpybox][bumpybox]
- [Pyblish Caozui][caoz]

[Event]: https://github.com/pyblish/pyblish-event
[Docks]: https://github.com/pyblish/pyblish-docks
[maya]: https://github.com/pyblish/pyblish-maya
[nuke]: https://github.com/pyblish/pyblish-nuke
[qml]: https://github.com/pyblish/pyblish-qml
[Napoleon]: https://github.com/pyblish/pyblish-napoleon
[Magenta]: https://github.com/pyblish/pyblish-magenta
[bumpybox]: https://github.com/Bumpybox/pyblish-bumpybox
[caoz]: https://github.com/pyblish/pyblish-caozui

<br>
<br>
<br>

# Organisation

Because some libraries depend on each other, it can sometimes be difficult to understand and maintain any arbitrary combination a user may have chosen installed at a given point in time. To solve this, a combination of libraries have been assembled into an optional *meta-library* called [Pyblish Suite][suite]. It's mission is to provide the user with a *supported combination* of libraries such that installation and updates never land a user with a broken combination, and such that there is a common ground at which we can communicate and submit bug reports.

**See also**

- [Pyblish Suite][suite]

[suite]: https://github.com/pyblish/pyblish-suite

<br>
<br>
<br>

# Distribution

The final piece of the puzzle is another meta-library regarding distribution. Each distribution provides binaries specific to a particular operating-system, such as Windows, OSX and Linux.

**See also**

- [Pyblish for Windows][win]
- [Pyblish for Mavericks][osx]
- [Pyblish for Ubuntu][linux]

[win]: [suite]: https://github.com/pyblish/pyblish-win
[osx]: [suite]: https://github.com/pyblish/pyblish-mavericks
[linux]: [suite]: https://github.com/pyblish/pyblish-ubuntu