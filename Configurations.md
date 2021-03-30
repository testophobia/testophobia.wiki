The following options are available in the Testophobia config file, or via the configuration object passed to the
Testophobia instance:

<sub>** Note - You can also create a .testophobia.config.js (with a leading dot) which can be used to override the other configuration values.  It uses the same structure as the main testophobia.config.js file.  This file can live in the CWD, parent directory, or your home directory (or ~/.config).</sub>

### testophobia.config.js

`projectDir`: (string) the desired root project directory for the project | default: cwd

`baseUrl`: (string) the domain of the website or application. Note: no pathing should be handled with this option. Accessing an individual test's page should be done in test files | default: http://localhost:6789

`golden`: (boolean) generate the golden screenshots | default: false

`delay`: (number) the amount of time (in ms) to delay before taking the screenshot for each test

`debug`: (boolean) provides additional output during tests, runs a full version of chromium, pipes browser console output to local CLI  | default: false

`bail`: (boolean) exit immediately upon first test failure  | default: false

`defaultTime`: (number) Posix time (in ms), to be used as the current date/time for any calls to new Date() or Date.now() | default: 2068786800000 (July 23, 2035)

`fileType`: (string) the image type to output (options: jpeg, png) (see [Image File Type](https://github.com/testophobia/testophobia/wiki/Optimizations#image-file-type)) | default: png

`quality`: (number) if jpeg fileType, the quality setting (1-100) for the image | default: 80

`browser`: (string|array) browser(s) to run the tests in. can be a single string or array of strings. options include: chromium, webkit, firefox | default: chromium

`dimensions`: (array) the type / dimensions for the browser window | default: desktop (1024x768) and mobile (375x812)

- `type`: (string) the desired name of the defined device/resolution/dimension

- `width`: (number, in px) the desired width of the screenshot

- `height`: (number, in px) the desired height of the screenshot

- `scale`: (decimal) the scale of the screenshot by percentage (from 0 to 1) (see [Image Scaling](https://github.com/testophobia/testophobia/wiki/Optimizations#image-scaling)) | default: 1

`clipRegions`: (array) Region of the window to capture (vs. the whole window) (see [Clip Regions](https://github.com/testophobia/testophobia/wiki/Optimizations#clip-regions)) | default null

- `type`: (string) dimension name this maps to

- `left`: (number, in px) the desired left of the screenshot

- `top`: (number, in px) the desired top of the screenshot

- `right`: (number, in px) the desired right of the screenshot

- `bottom`: (number, in px) the desired bottom of the screenshot

- `width`: (number, in px) the desired width of the screenshot, overriding `right`

- `height`: (number, in px) the desired height of the screenshot, overriding `bottom`

`testDirectory`: (string) desired file location for the test screenshots | default: ./testophobia/test-screens

`goldenDirectory`: (string) desired file location for the golden screenshots | default: ./testophobia/golden-screens

`diffDirectory`: (string) desired file location for the diff screenshots (failures) | default: ./testophobia/diffs

`threshold`: (decimal) sets the strictness of the comparison (from 0 to 1) | default: 0.2

`tests`: (string) glob path to test files

`delayModifier`: (decimal) number multiplied to every delay value to help fine tune the required amount of delay (see [Delay Modifier](https://github.com/testophobia/testophobia/wiki/Optimizations#delay-modifier))

`pageLoadMax`: (number, in millis) explicit maximum amount of time the pages take to load (instead of counting on _networkidle_) (see [Page Load Max](https://github.com/testophobia/testophobia/wiki/Optimizations#page-load-max))

`loadExtraDelay`: (number, in millis) additional milliseconds to wait after receiving _networkidle_, when initially loading the page

`before`: (function/Promise) Code to be run before the entire test suite starts, current args: [request](https://github.com/request/request)

`after`: (function/Promise) Code to be run after the entire test suite completes, current args: [request](https://github.com/request/request)

### Test Definition

Test definition properties:

`name`: (string) the name of the test (also used as the path, if path is not defined)

`path`: (string) the path to the page to be tested, relative to the baseUrl

`delay`: (number) the amount of time (in ms) on page load to delay before taking the first screenshot

`dimensions`: (array) declare additional dimensions for a test or override existing dimensions of the same `type`

`excludeDimensions`: (array) list of dimensions for which this test should be ignored

`threshold`: (decimal) sets the strictness of the comparison (from 0 to 1) at the test level

`clipRegions`: (array) `clipsRegions` override per test, see main config `clipRegions` | default null

`actionsClipRegions`: (array) if set, along with clipRegions, will affect all of the action screenshots, while clipRegions only affects the initial test screenshot | default null

`skipScreen`: (boolean) whether to skip taking the initial screenshot after loading

`before`: (function/Promise) Code to be run before the test starts, current args: [request](https://github.com/request/request)

`after`: (function/Promise) Code to be run after the test completes, current args: [request](https://github.com/request/request)

`actions`: (array) list of interactions to perform sequentially. Each action is an object consisting of an _Action Definition_.

### Action Definition

`description`: (string) unique description of the test action

`type`: (string) the type of action to run.  supported actions include:

- `click` - performs a mouse click against the specified target

- `scroll` - scrolls the element to the desired position

  - `scrollTop`: (number) the desired Y offset (in px) the element should be scrolled to

  - `scrollLeft`: (number) the desired X offset (in px) the element should be scrolled to

- `setProperty` - set a property on the target HTML element

  - `property`: (string) the desired property to set. examples: value, textContent

  - `value`: (string) the value to set on the property

- `setAttribute` - set an attribute on the target HTML element

  - `attribute`: (string) the desired attribute to set. examples: disabled, src

  - `value`: (string) the value to set on the attribute

- `removeAttribute` - remove an attribute on the target HTML element

  - `attribute`: (string) the desired attribute to remove. examples: disabled, src

- `keypress` - send a keypress event from the target element

  - `key`: (string) the KeyboardEvent key for the key event being dispatched.

- `mouseevent` - dispatch a mouse event on the target element

  - `eventName`: (string) the mouse event name, such as mousedown, mouseup, etc.

  - `clientX`: (number) the clientX for the mouse event.

  - `clientY`: (number) the clientY for the mouse event.

- `input` - mimic the keyboard _typing_ the value into the element

  - `value`: (string) the string of text to _type_ into the element

  - `replace`: (string) clear the existing text before typing the value

- `clearInput` - simulate a _select-all_ and _backspace_ on an input element

- `hover` - hover the mouse over the specified target

- `delay` - no action performed, but will allow for another screenshot after the delay

- `drag` - mouse down on the target, drag by an X/Y axis amount, and mouse up

  - `x`: (number) the amount to move the mouse on the X axis (positive or negative)

  - `y`: (number) the amount to move the mouse on the Y axis (positive or negative)

- `triggerOpenFileDialog` - click the target element (which opens a file dialog) and provide the file path as the chosen file

  - `filePath`: (string) the file path to the file that will be used (absolute or relative to the CWD)

`target`: (string) the target HTML element to perform the action on, as a selector.  Will attempt to cross shadowDOM boundaries.

`delay`: (number) the amount of time (in ms) to delay before taking a screenshot, after performing the action

`threshold`: (decimal) sets the strictness of the comparison (from 0 to 1) at the test action level

`clipRegions`: (array) `clipsRegions` override per action, see main config `clipRegions` | default null

`skipScreen`: (boolean) whether to skip taking a screenshot after performing the action

`excludeDimensions`: (array) list of dimensions for which the screen capture of the action should be ignored

`blurAfterAction`: (boolean) whether to unfocus the target element before the snapshot

`navigateBackAfterAction`: (boolean) navigate the browser back after the action and screenshot are performed

`hideMouse`: (boolean) move the mouse cursor off-screen before the snapshot