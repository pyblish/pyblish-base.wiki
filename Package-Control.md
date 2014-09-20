The Pyblish package control provides users with common functionality for accessing extensions for and integrations of Pyblish via the command-line.

```bash
$ pyblish install maya
```

### Piggyback `pip`

Initially, the installation mechanism piggybacks off of `pip` but will eventually support customised functionality that hook onto the installation process, such as modifying environment variables and placing package data outside of the normal Python installation that would otherwise be difficult to achieve using `setup.py` alone - e.g. locating host directories in order to augment host configuration with Pyblish-specific data.