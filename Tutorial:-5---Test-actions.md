Ok, so our first test isn't doing very much.  What we need now is to be able to add _user interactions_ to our tests and verify the page does what it should.  This is done using __Test Actions__, so let's explore that topic next.

Our dummy site contains a page with a contact form that the user would fill out, so that should work as good example for this tutorial.  We'll start by generating another test file:

```bash
> testophobia -i
😱 Starting Testophobia...
? Which type of file to generate? test
? Test name contact
? Test pathname (url minus origin) /contact.html
? Test file path testophobia/tests/contact/contact-test.js
~/tutorial/testophobia/tests/contact/contact-test.js created.
```

We can run this test (preceded by our golden run) and see the initial test passes:
 
```bash
> testophobia -g
😱 Starting Testophobia...
✔  Generation Complete [4 done]

> testophobia
😱 Starting Testophobia...
✔  Testing Complete [4 passed | 0 failed]
```

As you can see, this re-generated golden images for both of our tests, and then ran all of the tests again.  In this case though, we should have just run the new _contact_ page test, which we would do using a relative path:

```bash
> testophobia -g testophobia/tests/contact/contact-test.js 
😱 Starting Testophobia...
✔  Generation Complete [2 done]

> testophobia testophobia/tests/contact/contact-test.js 
😱 Starting Testophobia...
✔  Testing Complete [2 passed | 0 failed]
```

The path can also contain [globs](https://www.npmjs.com/package/glob#glob-primer) for more control over which files are executed.

Ok, now let's add a test action.  The first one we'll add is a __scroll__ action.  If you notice, the golden image generated for the contact page is a bit longer than our configured browser dimensions, so it would be good to scroll the page down and validate the whole thing.  We can do that by adding a scroll action to the _contact_ test:

```javascript
export default {
  "name": "contact",
  "path": "/contact.html",
  "actions": [
    {
      "description": "Scroll page to 500",
      "type": "scroll",
      "target": "html",
      "scrollTop": "500"
    }
  ]
};
```

Now, if we re-gen our goldens for this test, we would see we have two images for each test dimension now.  The initial state image and one where the browser has been scrolled.

One thing you may have noticed is that checking the golden images using your file manager might be getting tricky.  The file names of the images are not human-readable, and the images may be out of order.  __Testophobia Viewer__ to the rescue!

Just run `testophobia-viewer -g` and you'll be able to walk through your golden images.  It will show you the test description with the image, to more easily understand if you're seeing the image you expect to.

<img width="664" height="740" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-5-1.gif">
<br/><br/>

As we look at the golden images for the contact page, we might notice that the desktop version is scrolling between the two images, but the mobile version doesn't need to be scrolled, since it all fits in our currently configured dimensions for mobile.  So, we can modify our test to fix that, and skip generation of this action:

```javascript
  "actions": [
    {
      "description": "Scroll page to 500",
      "type": "scroll",
      "target": "html",
      "scrollTop": "500",
      "excludeDimensions": ["mobile"]
    }
  ]
```

We've told Testophobia to exclude the _mobile_ dimensions for this particular action; it will no longer generate or validate this action for mobile.

👉&nbsp;&nbsp;&nbsp;[Part 6](https://github.com/testophobia/testophobia/wiki/Tutorial:-6---Test-actions-2) - Test Actions - part 2