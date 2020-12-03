# ** The Recorder extension has been discontinued **

The Testophobia library and viewer application provide a great 1-2 punch for testing and resolving failures.  However, it becomes a _trifecta_ with the use of the __Testophobia Recorder__.

Some folks would rather use a GUI to create and edit tests than write JavaScript files manually, and the Recorder has you covered!  But even if you'd rather edit the test files directly, it can prove to be quite a chore trying to get your _action targets_ right: look at your source files or use the browser's element inspector, find what you believe to be the right _selector_, put that in your test, generate the goldens, view the goldens, only to find out that it's not quite right.  Then doing that over and over until it finally works.  There must be a better way!™  

The Recorder is a Chrome DevTools extension baked into a copy of Chromium.  It allows us to create/edit our Testophobia tests using the DevTools element inspector directly, and gives us the ability to playback our actions in the browser to confirm they work.

Let's walk through an example to get an idea of how awesome the Recorder is.  We'll start by running this command in the root of our project:

```bash
> testophobia-recorder
```

This should launch Chromium, as well as automatically show the _DevTools_ window.  The _Elements_ panel of the DevTools should be selected by default.  We can then access the Testophobia tab in the right-hand sidebar of the Elements panel.

We're presented with the list of existing tests, with the ability to create a new test, edit the test metadata, or edit the overall project configs.  We can also click on the tests to edit/playback the actions of a given test.  Let's click the _contact-test.js_ and playback the current actions:

<img width="664" height="885" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-7-1.gif">
<br/><br/>

That's pretty useful.  Now let's also add a couple of new actions via the Recorder.  Here we'll use the search control in the header bar.  We need to click the magnifying glass icon, enter some text, and then click the submit button:

<img width="664" height="885" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-7-2.gif">
<br/><br/>

👉&nbsp;&nbsp;&nbsp;[Part 8](https://github.com/testophobia/testophobia/wiki/Tutorial:-8---Conclusion) - Conclusion
