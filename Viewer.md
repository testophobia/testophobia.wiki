# Testophobia Viewer

Testophobia includes a web-based viewer tool, for comparing and resolving test failures.  When a test run has failures,
the viewer will automatically be displayed in your default browser.

<img width="320" height="289" src="https://raw.githubusercontent.com/testophobia/testophobia/HEAD/docs/images/testophobia-viewer2.gif">
<img width="320" height="289" src="https://raw.githubusercontent.com/testophobia/testophobia/HEAD/docs/images/testophobia-viewer.gif">

The viewer provides a handy slider to quickly compare the test image and its corresponding golden image.  You also have
the ability to display the __image diff__ (and adjust its opacity), as it is sometimes difficult to locate subtle
differences in test failures.

Finally, in the event that the test image is in fact valid, and should replace the current golden snapshot as the new
golden, you can use the __Apply Golden__ feature of the viewer to apply the new image, without the need to perform
another _--golden_ run.

The viewer can also be used to view your golden images, in order to manually validate them. To launch the viewer in this
way, run this command in your testophobia project root (where your testophobia.config.js file lives):

```bash
$ testophobia-viewer -g
```