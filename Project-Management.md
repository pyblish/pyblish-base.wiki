# Publish for Asana

![](https://dl.dropbox.com/s/xv9guhhz0cpu0f4/asana3.png?dl=0)

Hi all,

I'd like to propose an integration of Publish into [Asana][], an online task management suite.

Asana is free and works similar to Shotgun and FTrack, but on a smaller scale. The integration would be in the form of events being published onto Asana so that users subscribed to the corresponding tasks can get notifications about events. It could also constitute a global location upon which all events are logged and tracked.

I think that starting with Asana will make our transition a bit smoother when heading into Shotgun and FTrack, as Asana isn't big enough to get lost in detail or hung up on perfection.

- [Use Case](#use-case)
- [Architecture](#architecture)
 - [Users](#users)
 - [Project Overview](#project-overview)

[Asana]: http://asana.com

# Use Case

For a basic use-case, this is how I'm imagining it:

1. **Updating an existing asset**

 ```
1.1. USER publishes ASSET
1.2. Update is registered with Asana for the associated project
1.3. Other USERS are notified via Asana of the new ASSET.
```

2. **Creating a new asset**

 ```
2.1. USER creates INSTANCE
2.2. USER published INSTANCE for the first time
2.3. New INSTANCE is added to "Assets" within corresponding project
```

3. **Updating asset with comment**

 ```
3.1. USER publishes instance with COMMENT
3.2. Asana is updated with update
3.3. COMMENT is added to update
3.4. Users subscribed to the ENTITY are notified with comment.
```

# Architecture

Technically, the integration could take the form of a *conform* plugin; a post-process that happen after selection, validation and extraction has completed. Each instance in within the scene could maintain a reference to its corresponding task within Asana.

![](https://dl.dropbox.com/s/8rijreaxmx8aix4/asana1.png?dl=0)

The plugin could then use this information to make a connection to Asana and transmit the event.

### Users

Asana, like Shotgun et. al. operates on the assumption that users are logged in. For Publish to make alterations to a project in Asana, it must have access to.

![](https://dl.dropbox.com/s/09b1daq2t0e60tn/asana4.png?dl=0)

### Project Overview

Asana has the notion of a Project Overview. Publish could append events here too, so that users interested in global events can be notified. Maybe upon important or breaking changes.

![](https://dl.dropbox.com/s/ixjwn9q15gmdvs5/asana2.png?dl=0)