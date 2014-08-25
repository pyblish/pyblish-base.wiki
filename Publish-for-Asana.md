[[/images/asana-publish.png]]

Asana is a free task management suite similar to Shotgun and FTrack. Users register with Asana and can subscribe to changes within.

[Asana]: http://asana.com

# The Problem

Asana features support for managing tasks which can be used as containers for assets, shots, levels or any arbitrary abstract entity. It allows users to comment, subscribe and upload images, video and any binary data to each task.

In production, it can sometimes be difficult to stay on top of changes happening around you. Publish is a great step towards providing a focal point for all of that, but it falls short on keeping artists updated with anything it does.

Using Asana, Publish could potentially push events coming from a particular asset towards its corresponding task. Any user subscribed to the task would then be able to receive a notification, along with other notifications provided by human co-workers.

# Architecture

Technically, the integration could take the form of a *conform* plugin; a post-process that happen after selection, validation and extraction has completed. Each instance in within the scene could maintain a reference to its corresponding task within Asana.

[[/images/asana1.png]]

The plugin could then use this information to make a connection to Asana and transmit the event.

```python
class ConformWithAsana(Conform):
    families = ['model']

    def process(self, context):
        asana_api = asana.AsanaAPI(key='053518495319875')

        for instance in context:
             asana_api.update_task(instance.config.get('asanaRef'),
                                   notes='{instance} was just published!'.format(
                                       instance=instance.name))
```

### Project Overview

Asana has the notion of a *Project Overview*. Along with publishing events into each individual task, so that users subscribed to those particular tasks will receive notifications, Publish could also publish events here, so that users interested in the global state of a project can be notified too - maybe upon important or breaking changes.

[[/images/asana2.png]]