Pyblish is a plugin-based framework, which means that everything that it does is done by plugins. The surrounding code simply finds them and triggers them at the opportune time. Let's have a look at how it does this.

# Process

Plugins are categorised into the four distinct processes; Selection, Validation, Extraction and Conform.

### ![](https://dl.dropbox.com/s/cc7ykxejnwzkdpu/process2.png?dl=0)

**Selection** is the process of gathering information about the content you wish to publish. This information may be things such as the currently logged on user, the time of day and, perhaps most importantly, which part of a working file you are interested in sharing with others.

For example, if your working file contains a `Cube`, `Sphere` and `Torus`, you may wish to see the `Sphere` published.

This information is collected into something called "The Context". The context represents the information that will be passed on to subsequent plugins, such as Validation.

**Validation** is the step perhaps most associated with publishing. These plugins look at the information collected from **Selection** and *validates* it. A validation may be *"Make sure all names end with a three-letter extension"*.

Let's call this plugin *"Validate Naming Convention"*.

Once finished, the context will be passed on to **Extraction**. **Extraction** will look at what has been collected at **Selection** and *extract* it from your application, typically onto disk.

However, **Extraction** can only occur if validation was successful. This is one of the key tenets of publishing. We only want data extracted if it lives up to the criteria set forth by your organisation. Luckily for us, our `Sphere` was called "MySphere_GEO" and is therefore valid.

Once our `Sphere` resides on disk, it is time for the final step of publishing - **Conform**.

**Conform** is the process of integrating the extracted content into the rest of your pipeline. This includes placing the files where you typically store this kind of data, spheres in this case, and possibly register the event with a central database, such as an online task tracking solution.