Testophobia provides a JavaScript API for running tests within a Node.js environment.

```javascript
//import the Testophobia library
const {Testophobia} = require('./node_modules/testophobia/lib/testophobia');

//create a Testophobia instance, and configure
const tp = new Testophobia({
  projectDir: '/path/to/project/dir',
  baseUrl: 'http://localhost:6789',
  golden: false,
  tests: [
    {
      name: 'home',
      path: 'home',
      actions: [
        {
          description: "Click the button",
          type: 'click',
          target: '#btn'
        }
      ]
    }
  ]
});

//run the tests
const result = await tp.run();
```

You can also pass a path/glob for tests as a parameter to the Testophobia run() method to perform tests programmatically:

```javascript
const result = await tp.run('tests/about/*-test.js');
```

Examples using the JavaScript API can be found in the _examples/javascript-api_ directory.