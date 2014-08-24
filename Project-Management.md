Hi all,

I'd like to propose an integration of Publish into [Asana][], an online task management suite.

Asana works similar to Shotgun and FTrack et. al. but much less feature-rich and free. The integration would be in the form of events being published onto Asana so that user's subscribed to the corresponding tasks can get notifications about the event, but also so that all publishes get summarised in one location so as to provide an overview of what is happening within production.

[Asana]: http://asana.com

### Use-case

For a basic use-case, this is how I'm imagining it:

```
1. USER updates ASSET
2. USER publishes ASSET
3. Update is registered with Asana for the associated project
4. Other USERS are notified via Asana of the new ASSET.
```

### Architecture

Technically, the integration could take the form of a *conform* plugin; a post-process that happen after selection, validation and extraction has completed. Each instance in within the scene could maintain a reference to its corresponding task within Asana.

![](https://dl.dropbox.com/s/8rijreaxmx8aix4/asana1.png?dl=0)
