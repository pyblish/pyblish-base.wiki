# ![](https://dl.dropbox.com/s/jkx9hyokp809t9a/git-publish.png?dl=0)


Publish for Git is about running validations upon each commit or push, either directly after or before.

Git already has a mechanism for running tests at certain points during commit, push or pull called "[hooks][]". Hooks can be both a shell or Python script and could potentially run any number of tests upon the code being committed.

# The Problem

However, it doesn't provide any one particular method of writing tests. This can make it tricky to expand upon the technique with for example a GUI. Using Publish, tests can be written into the plug-in architecture and thus provide users with some additional benefits:

1. Mandatory or optional tests controlled by each user.
1. A graphical overview of how things are going.
1. Help and auto-corrects when things go wrong.
1. The construction of tests via our Node graph.
1. As validations conform to a given interface, they are natively shareable

# Architecture

Each validation would take the form of a Validation and would run at each pull, push, commit or merge, either before or after.

```python
class ValidateLatestCommit(Validator):
    # Ensure user has the latest commit
    families = ['before-push']
    hosts = ['git']

class ValidateCommit(Validator):
    # Ensure code passes standard Python tests and Publish validations
    families = ['before-commit']
    hosts = ['git']

class ValidateMerge(Validator):
    # Ensure merge went as it should
    families = ['before-commit', 'after-commit']
    hosts = ['git']
```

[hooks]: http://git-scm.com/book/en/Customizing-Git-Git-Hooks