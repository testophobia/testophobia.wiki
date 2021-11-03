The __testophobia__ command optionally takes a few additional arguments:

`[<file|directory|glob> ...]`: Tests can be run ad-hoc by passing the path/[glob](https://www.npmjs.com/package/glob#glob-primer) as a parameter.  This overrides the
__tests__ configuration value. Example:

```
$ testophobia "path/to/my/tests/**/*-test.js"
```
<sup>** Be sure to quote your glob path, to avoid shell expansion.</sup>

`--max-parallel [num] | -p [num]`  The maximum number of tests to run concurrently. (otherwise, tests run in series)

`--bail | -b`: exit immediately upon first test failure

`--debug | -d`: provides additional output during tests, runs a full version of chromium, pipes browser console output to local CLI

`--golden | -g`: generate the golden screenshots

`--browser | -w`: override the configured browser(s). use one of: <chromium|firefox|webkit>

`--init | -i`: generate a Testophobia config file or test file

`--skip-viewer | -s`: prevents the Testophobia viewer from displaying automatically on test failure

`--verbose | -v`: provides additional output during Testophobia invocations

`--statistics | -n`: output the test statistics only

`--clear | -c`: deletes all of the generated test/diff images and directories.  Add the `-g` option to also delete the goldens directory.  Include path/glob to further control what is deleted, e.g. `testophobia -c "testophobia/*/mobile/*/*.jpeg"` to delete all golden/diff/test images found in _mobile_ folders

`--log-output |  -l`: logging the output rather than a terminal output (ex: for Continuous Integration)

`--write-xml | -x`: Write out a junit formatted xml file for Continuous Integration
