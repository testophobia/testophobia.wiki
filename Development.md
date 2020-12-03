## Core Library Automated Tests

The core Testophobia library has a set of __Black Box__ tests that are used for regression testing, and are located in the _tests/blackbox_ directory.  The
tests are run against a specific test page, so serving this page is step #1:

```bash
> yarn serve:site
```

Once the page is served, you can execute the black box tests in another terminal:

```bash
> yarn test
```

If you want to also view the code coverage report of the blackbox tests, instead run the tests with:

```bash
> npx nyc yarn test
```

and then view the coverage info by navigating to [http://localhost:8080](http://localhost:8080) after serving the coverage page via:

```bash
> yarn serve:coverage
```

Also, it can be useful to view the verbose test output when troubleshooting tests. To see this output, replace `yarn test` in the previous commands with
`ava -v`.


## Testophobia Viewer Automated Tests

There are a set of Testophobia tests to regression test the __Testophobia Viewer__.  These tests are found in the _viewer_ directory, and also rely on the
mocked version of the viewer, found in the _viewer-mocked_ directory.

To execute these tests, open a terminal in the _viewer-mocked_ directory, and then run:

```bash
> ../bin/testophobia-viewer
```

This will serve the viewer instance that we'll use for testing.  You can close the viewer in the browser, we just need the viewer running in the termimal.

Now, in another terminal, navigate to the _viewer_ directory and run:

```bash
> ../bin/testophobia -s testophobia/tests/failures/failures-test.js
```

This will execute some Testophobia UI tests against the viewer.  Should you have failures, remember to stop the testophobia-viewer in your other terminal, and
then run `../bin/testophobia-viewer` in the _viewer_ directory, to view these failures.

There's also tests for the `-g` (golden) version of the viewer.  Running these tests is similar.  First, in _viewer_mocked_, run:

```bash
> ../bin/testophobia-viewer -g
```

And in your other terminal in the _viewer_ directory, run:

```bash
> ../bin/testophobia -s testophobia/tests/golden/golden-test.js
```


## Testophobia Recorder Automated Tests

# ** The Recorder extension has been discontinued **

There are also a set of Testophobia tests to regression test the __Testophobia Recorder__.  These tests are found in the _recorder_ directory.

To execute these tests, open a terminal in the _recorder_ directory, and then run:

```bash
> node recorder-mock-server.js
```

This serves a mocked instance of the recorder to execute Testophobia tests against.  Now, in another terminal, navigate to _recorder/extension_ and run:

```bash
> ../../bin/testophobia
```

