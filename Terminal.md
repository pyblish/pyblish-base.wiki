# The Terminal

In the following chapters, we will learn about and actually perform publishing. We will be using the command-line interface of Pyblish, also known as `cli`, so before we get started let's have a quick look at how to use it.

### Running

You can access Pyblish from the command-line by typing `pyblish`.

```bash
$ pyblish
```

Doing so will provide you with some instruction on how the `cli` works, but stick with me and I'll give you the gentle introduction. The next thing you'll need to do is tell `pyblish` what you would like to do. Let's try publishing.

```bash
$ pyblish publish
```

`publish` is a *sub-command* of of `pyblish`, which means it comes with its own helpful documentation and flags. Once complete, it will have printed some useful information for you.

```bash
Pyblish 1.0.1 - publish

Custom data @ C:\Users\marcus\Desktop\data.yaml
Custom configuration @ C:\Users\marcus\Desktop\config.yaml

Available plugin paths:
    - C:\Users\marcus\Desktop\github\pyblish\pyblish/plugins
    - c:/offline_plugins

Available plugins:
    - ExtractReversedFiles
    - SelectCurrentDate
    - SelectCurrentWorkingDirectory
    - SelectFiles
    - SelectCurrentUser
    - ValidateNamingConvention
    - ValidateFiles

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

Don't worry if this isn't the exact results you are getting, the gist of it should however remain the same.

### The gist of it

- The `pyblish` version number and sub-command
- Custom data
- Custom config
- Available paths
- Available plugins
- Plugins

Let's go through these one at a time.

##### Version number

At the very top, `pyblish` tell you which version of `pyblish` initiated the command. In our case, this is `1.0.1` and the sub-command is, as we would expect, `publish`.

##### Custom data and config

Right under that is an indication of where, if any, custom data and configuration resides. We'll head into a little bit more detail on these two later.

##### Available paths and plugins

Available paths and plugins provides you with an overview of which paths are being used for discovery and which plugins were ultimately found at these paths. You can think of it as an itinerary of a publish about to take place.

##### Plugins

Finally, each processed plugin is listed, along with any messages it produces which in this case are none.

You may be wondering what actually happened. Did we make a publish? If so, what exactly did we publish? Well, truth be told we didn't actually publish anything. We merely told `pyblish` to publish the current working directory.

Let's get to the bottom of this next.

# Publishing

Now that we've got our foothold on the command-line, let's try making a publish actually do something. In this chapter, we are going to:

- Select files of a certain type
- Validate that no file contains upper-case letters in its name
- Copy the files to a new directory with their names reversed
- Print a pretty message to the console about what just happened

[works](#how-it-works)