The Testophobia library and viewer application provide a great 1-2 punch for testing and resolving failures.  However, it becomes a _trifecta_ with the use of the __Testophobia Recorder__.

Some folks would rather use a GUI to create and edit tests than write JavaScript files manually, and the Recorder has you covered!  But even if you'd rather edit the test files directly, it can prove to be quite a chore trying to get your _action targets_ right: look at your source files or use the browser's element inspector, find what you believe to be the right _selector_, put that in your test, generate the goldens, view the goldens, only to find out that it's not quite right.  Then doing that over and over until it finally works.  There must be a better way!™  

The Recorder is a Chrome DevTools extension baked into a copy of Chromium.  It allows us to create/edit our Testophobia tests using the DevTools element inspector directly, and gives us the ability to playback our actions in the browser, to confirm they work.

Let's walk through an example to get an idea of how awesome the Recorder is.


