Ok, so our first test isn't doing very much.  What we need now is to be able to add _user interactions_ to our tests and verify the page does what it should.  This is done using __Test Actions__, so let's explore that topic next.

Our dummy site contains a page with a contact form that the user would fill out, so that should work as good example for this tutorial.  We'll start my generating another test file:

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

As you can see, this re-generated golden images for both of our tests, and then ran all of the tests again.  In this case, we should have just run the new _contact_ page test, which we would do using a relative path:

```bash
> testophobia -g testophobia/tests/contact/contact-test.js 
😱 Starting Testophobia...
✔  Generation Complete [2 done]

> testophobia testophobia/tests/contact/contact-test.js 
😱 Starting Testophobia...
✔  Testing Complete [2 passed | 0 failed]
```

The path can also contain [globs](https://www.npmjs.com/package/glob#glob-primer) for more control over which files are executed.

