With your config file created, the next step is to create a test file.  We'll generate one of those now, against the home page of our site.  This is also done with the `testophobia -i` command:

<img width="664" height="294" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-3-1.gif">
<br/><br/>

This'll spit out a pretty sparse test file to _testophobia/tests/home/home-test.js_.  However, this _is_ enough for us to attempt our first test run.  Make sure your web server is serving the __site__ folder!

Since we don't have any golden images for our site yet, that is our first mission.  So, run the `testophobia -g` command in the root of your project:

<img width="664" height="294" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-3-2.gif">
<br/><br/>

after which you'll have a golden image for each browser dimension you've configured.  The default is a _desktop_ and a _mobile_ dimension.  

```bash
> tree testophobia
testophobia
├── golden-screens
│   ├── desktop
│   │   └── home
│   │       ├── 9nLGvMUKhvYNzLezgt.jpeg
│   │       └── manifest
│   └── mobile
│       └── home
│           ├── 9nLGvMUKhvYNzLezgt.jpeg
│           └── manifest
└── tests
    └── home
        └── home-test.js
```
<br/>

For good measure, let's run the tests now, and confirm that we have a match:

<img width="664" height="294" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-3-3.gif">
<br/><br/>

👉&nbsp;&nbsp;&nbsp;[Part 4](https://github.com/testophobia/testophobia/wiki/Tutorial:-4---Handling-test-failures) - Handling Test Failures