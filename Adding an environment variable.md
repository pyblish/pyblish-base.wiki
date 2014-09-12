Adding an environment variable can be done in a few ways. On Windows, you can use the [`set`][set] command.

```bash
$ set PYTHONPATH c:\my_custom_path
```

However `set` only modifies a currently active process. In this case, once you close your terminal, the modification will be lost.

A persistent method of writing environment variables is via the use of [`setx`][setx]

```bash
# WARNING: This will overwrite the variable you modify
$ setx PYTHONPATH c:\my_custom_path
```

To instead append to an existing variable, you can use string substitution.

```bash
# Append to variable
$ setx PYTHONPATH %PYTHONPATH%;c:\my_custom_path
```

To find out whether or not the variable exist, use `set` without value.

```bash
$ set PYTHONPATH
Environment variable PYTHONPATH not defined
```

[set]: http://ss64.com/nt/set.html
[setx]: http://ss64.com/nt/setx.html

Note that programs won't see a change in environment until it has been restarted. For more help, see here: 
http://www.computerhope.com/issues/ch000549.htm