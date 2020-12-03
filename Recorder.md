## Chrome DevTools Extension

# ** This is extension has been discontinued **

Testophobia also includes a Chrome DevTools extension that you can use to edit tests and easily record a set of
Testophobia _actions_.

<img width="511" height="231" src="https://raw.githubusercontent.com/testophobia/testophobia/HEAD/docs/images/testophobia-recorder.png">

This allows you to use the power of Chrome DevTools to easily __find__ DOM elements that you need to target for actions,
and then __configure__ the action with the necessary parameters.  You can __playback__ the actions, to make sure they
work as desired, and when you're satisfied, you can __save__ the Testophobia test file.

To use, run this command in your testophobia project root (where your testophobia.config.js file lives):

```bash
$ testophobia-recorder
```

This will launch an instance of Chromium, with the extension loaded, and will recognize your existing tests and
configurations. Once Chromium is launched, just select _Testophobia_ in the sidebar tabs of the devtools
_elements_ panel to use the extension.
