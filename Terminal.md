# The Terminal

In the following chapters, we will learn about and actually perform publishing. We will be using the command-line interface of Pyblish, also known as `cli`, so before we get started let's have a quick look at how to use it.

### Running

You can access Pyblish from the command-line by typing `pyblish`.

```bash
$ pyblish
```

Once you've called the command, it will print a set of useful information for you, including at which paths it is looking for plugins along with which plugins it will end up using.

```bat
Pyblish 1.0.3 - publish

Custom data @ C:\Users\marcus\Desktop\data.yaml
Custom configuration @ C:\Users\marcus\Desktop\config.yaml

Available plugin paths:
    - C:\Users\marcus\Desktop\github\pyblish\pyblish\plugins
    - c:\offline_plugins

Available plugins:
    - ExtractReversedFiles
    - SelectCurrentDate
    - SelectCurrentWorkingDirectory
    - SelectFiles
    - SelectCurrentUser
    - ValidateNamingConvention
    - ValidateFiles
```

Some important points to take away from this;

1. It shows you which, if any, custom data has been passed to the context during execution, along with custom configuration file. The configuration file may influence from which plug-in paths plugins are being discovered.
2. It then prints each path it will look within when discovering plug-ins.
3. Followed by the actual plugins found. Keep in mind that not all of these plug-ins may actually process, as it depends on their compatibility with the corresponding instances.

```bash
$ pyblish --help
```
`--help` is a flag and passing it to `pyblish` will have it print some documentation for us on how the `cli` works, but stick with me and I'll give you the gentle introduction. 

In addition to passing flags, you can pass commands. Let's try the `publish` command.

```bash
$ pyblish publish
```

This command will perform a publish. The main difference in output from this command to just calling `pyblish` is at the bottom.

```bash
SelectCurrentDate...
SelectCurrentWorkingDirectory...
SelectFiles...
SelectCurrentUser...
ValidateNamingConvention...
ValidateFiles...
ExtractReversedFiles...

--------------------------------------------------------------------------------
                                                               Time taken: 0.05s
```

You'll notice that each of the plugins found are listed once more, but this time, it is their execution along with any potential messages they produce that is being listed. 

> "But", you may ask, "..what exactly did we publish?"

In short, nothing. Let's take a closer look.

# Publishing

Now that we've got our foothold on the command-line, let's try making a publish actually do something.

In this chapter, we will:

1. Select files from a directory
2. Validate that no file is above a certain size
3. Compress files
4. Print a message to the user about what has happened

[works](#how-it-works)