[[/images/what-is-publishing3.png]]

```
1. Data is produced by artists and technical directors.

2. Data is organised into files and folders for shared access.

3. Invalid data is passed through from time to time and the recipient
   is typically the one to discover that. A process otherwise known
   as "passing shit downstream".

4. Data is validated before reaching your asset management system.

5. There are quite a few less variables to keep track of, now that
   data is consistent.

6. No invalid data exists, promise!
```

### Why Publishing?

Publishing is used as a means of quality assuring output from many individual artists so as to streamline retrieval, automation and understanding of an otherwise overwhelming amount of data.

### History

Publishing in content creation is the equivalent of testing in software development; primarily black-box testing.

- See also [Types of testing](http://www.softwaretestinghelp.com/types-of-software-testing/) ![](http://www.bcbs.com/assets/images/external_link.gif)
- See also [Process](process)

I'll try and draw some lines between traditional software testing and testing in content creation.

> The term `producer` is used to refer to both artists and technical directors.

#### Black box testing

In software development, black box testing is:

> Internal system design is not considered in this type of testing. Tests are based on requirements and functionality.

To us, this means tests constructed outside of the domain of each producer; such as ensuring that the scale of a geometric model falls within reasonable bounds of a given project, or that the range being pyblished matches that of the range registered with a particular shot.

These are the most common form of testing done in content creation and corresponds to the [validators](validation) of Pyblish.

#### Unit-testing

Unit-testing in software development is:

> Testing of individual software components or modules. Typically done by the programmer and not by testers, as it requires detailed knowledge of the internal program design and code. may require developing test driver modules or test harnesses.

To us, this means tests produced by the producer. These may very well be the most typical tests produced in software development but are very rare in content creation as it would typically involve some form of programming.

#### Regression testing

In software development, regression testing is:

> Testing the application as a whole for the modification in any module or functionality. Difficult to cover all the system in regression testing so typically automation tools are used for these testing types.

To us, this may involve ensuring that an update to a character rig works with animation produced by a prior version. Or that no seams are visible when a given texture is being applied to a geometric model.

#### Integration testing

> Testing of integrated modules to verify combined functionality after integration. Modules are typically code modules, individual applications, client and server applications on a network, etc. This type of testing is especially relevant to client/server and distributed systems.

To us, this may involve ensuring that a displacement-map made in Pixologic Zbrush works together with a mesh created in Autodesk Maya.

#### References

- [Quality GuAard](http://www.martintomoya.com/tools_info.html)
- [Shotgun](https://toolkit.shotgunsoftware.com/entries/23469612-Publishing-and-Sharing-your-Work)
- [FTrack Maya](http://support.ftrack.com/customer/portal/articles/1335406-maya-integration)
- [FTrack Tutorial](http://api.ftrack.com/developing/api_tutorial/publishing.html)

#### [Next: Scope >>](scope)
