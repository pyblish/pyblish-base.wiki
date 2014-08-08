[![][p1]](architecture,-selection) ![][line] [![][p2]](architecture,-validation) ![][line] [![][p3]](architecture,-extraction) ![][line] [![][p4]](architecture,-conform)

[p1]: https://github.com/abstractfactory/publish/blob/master/images/process/process_01.png
[p2]: https://github.com/abstractfactory/publish/blob/master/images/process/process_03_off.png
[p3]: https://github.com/abstractfactory/publish/blob/master/images/process/process_05_off.png
[p4]: https://github.com/abstractfactory/publish/blob/master/images/process/process_07_off.png
[line]: https://github.com/abstractfactory/publish/blob/master/images/process/process_02.png

## Architecture

![](http://i2.wp.com/listverse.com/wp-content/uploads/2012/11/1000%2520Zaha%2520Nuragic%2520water%2520level%2520view.jpeg)

```bash
 __________            _____________
|          |          |             |
|   HOST   | -------> | File-system |
|__________|          |_____________|
```

```bash
# Legend
____ Solid lines represents user actions.
---- Dotted lines represent background non-interactive messages.
```

![](https://dl.dropbox.com/s/1497vfctdjm31xc/uml_process_messages.png)


#### [Next: Process >>](process)