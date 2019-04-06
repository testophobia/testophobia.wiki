# Command Line Options

The __testophobia__ command optionally takes a few additional arguments:

`[<file|directory|glob> ...]`: Tests can be run ad-hoc by passing the path/glob as a parameter.  This overrides the
__tests__ configuration value. Example:

```
$ testophobia path/to/my/tests/**/*-test.js
```

`--bail | -b`: exit immediately upon first test failure

`--debug | -d`: provides additional output during tests, runs a full version of chromium, pipes browser console output to local CLI

`--golden | -g`: generate the golden screenshots

`--init | -i`: generate a Testophobia config file or test file

`--skip-viewer | -s`: prevents the Testophobia viewer from displaying automatically on test failure

`--verbose | -v`: provides additional output during Testophobia invocations

`--clear | -c`: deletes all of the generated golden/test/diff images and directories