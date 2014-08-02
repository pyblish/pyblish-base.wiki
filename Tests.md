![](http://trojan-killer.net/wp-content/uploads/You-shall-not-pass.jpg)

Publish is developed in a [test-driven development][tdd] style. As such, for each major aspect of Publish, one or more tests are constructed prior to starting any development. When development finishes, tests are expected to run.

- Current tests
 - [Publishing a model][model]
 - [Publishing a rig][rig]
 - [Publishing shots][shots]

[model]: https://github.com/abstractfactory/publish/tree/master/resources/tests/full/individual_asset_test
[rig]: https://github.com/abstractfactory/publish/tree/master/resources/tests/full/associated_assets_test
[shots]: https://github.com/abstractfactory/publish/tree/master/resources/tests/full/individual_shot_test

### What is a test?

A test is meant to be a plausible scenario, captured in the form of a WORKSPACE. The idea is for Publish to be successfully run within any test. Tests are expected to highlight expected behaviour much faster than an implementation.

### Writing tests

Like in TDD using Python, tests should typically conform to a standard so that others can provide tests for suggested features or changes in a manner that can be properly discussed and examined as a community.

- [Be concise](#be-concise)
- [Self-contained](#self-contained)
- [Use fixtures](#use-fixtures)

#### Be concise

Try and keep tests focused and to the point and try not to mix multiple concerns within a single tests. For example, if your test is focused on selecting instances within a scene, try and limit the contents of your test as such. This isn't always feasible of course, sometimes it is necessary to select before you can validate, but if validation is the topic of a test, try to keep selection as straightforward as you can.

#### Self-contained

Keep tests self-contained. When referencing other resources, use relative paths, as opposed to absolute, so that others can run your tests.

#### _test

Ensure that each test ends with "_test" so that we can automate the process of running tests.

#### Use fixtures

Fixtures serves as the root of a test. In the simplest of cases, this is simply the current working directory in which files are saved while working. Maya works under the assumption that files are saved in a "scenes" subdirectory and has surrounding directories that go with it; other software follow a similar paradigm and the test may also include these "template" directory structures.

If tests involve a greater portion of resources, such as multiple assets and shots, then a larger portion of the hierarchy may be included as well; maintaining any inner references to resources such as animation rigs referencing models and models referencing textures and so forth.

```bash
# Minimal fixture
project/
    my_test.ma
    published/
        v001/

# Small fixture
project/
    scenes/
        my_test.ma
    published/
        v001/

# Full project fixture
project/
    assets/
        Peter/
            maya/
                scenes/
                    my_test.ma
                published/
                    v001/
        Harry/
        MaryJane/
    shots/
        1000/
        2000/
```

#### Examples

See the [tests](https://github.com/abstractfactory/publish/tree/master/resources/tests) directory for examples on how tests look and for guidance on how to write your own tests.

[tdd]: http://en.wikipedia.org/wiki/Test-driven_development