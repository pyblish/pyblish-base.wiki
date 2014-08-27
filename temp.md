I fought this beast not too long ago, with deeply nested widgets communicating with the top-most one for user feedback.

I tried a number of solutions, documented [URL="https://github.com/abstractfactory/labs/tree/master/python/messaging/eventhandling"]here[/URL], but in a nutshell there where three variations

- Globals (outer-most object passing directly to inner-most)
- Chain-of-responsibility (every object passing messages along)
- Signals (a compromise)

Globals was the most successful attempt initially, as all problems I was having just magically disappeared and the world seemed at peace. However once the infatuation faded, a number of other issues surfaced; mainly about understanding how things worked after some time has passed and I not longer had intricately detailed information about what I did in the past. I think it goes without saying, globals isn't fit for this problem.

[URL="https://github.com/abstractfactory/labs/blob/master/python/messaging/eventhandling/withpubsub.py"]With PubSub[/URL] implements this solution, and though pubsub seems to be working for many and is a replica of typical message-passing which also has promise, I came to the conclusion that it created more problems that it solved.

Justin Israel contributed this other solution which works in a similar fashion, [URL="https://github.com/abstractfactory/labs/blob/master/python/messaging/eventhandling/witheventfilter.py"]With Event Filter[/URL]

Chain-of-responsibility made a lot of sense to me and I made two separate implementations of it.

- [URL="https://github.com/abstractfactory/labs/blob/master/python/messaging/eventhandling/withcustomcascading.py"]With Custom Cascading[/URL]
- [URL="https://github.com/abstractfactory/labs/blob/master/python/messaging/eventhandling/withqevent.py"]With QEvent[/URL]

Qt's Event system works with chain-of-responsibility. All of its events are passed from widget to widget up the parent hierarchy, much more simply than you might expect. So the first example, custom cascading, implements the behaviour of this into a custom QWidget and mimics its usage. The end result is custom events being passed up the chain and finally delivered to the top-most widget.

This did however pose a problem when implementing widgets that relied on subclasses of QWidget, such as QLineEdit, as you would then have to implement the method there too.

So the second approach is subclassing QApplication, which seemed the recommended approach. The reason it isn't used directly is that custom user events aren't propagated

The Compromise.

[URL="https://github.com/abstractfactory/labs/blob/master/python/messaging/eventhandling/withmvc.py"]With MVC[/URL]