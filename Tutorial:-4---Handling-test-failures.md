So far in this tutorial, we've created a new project and wrote our first test, and that test is passing consistently.  Now we want to take a look at the workflow of handling test failures.  So, let's cause our test to break!  

Since the test we wrote so far only validates the initial render of our home page, we'll want to make a change that will affect it accordingly.  I'll make a typo in the title of the first article of the page, and then rerun the test.

<img width="664" height="294" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-4-1.gif">
<br/><br/>

Once the test run finishes, we can see the errors listed in the console.  In addition, the __Testophobia Viewer__ tool is launched automatically in your browser.  With this tool, we can look at the failures in detail, and even display an overlay to help isolate subtle differences in the images.  We can also see additional test details and page through each of the failures.

<img width="664" height="741" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-4-3.gif">
<br/><br/>

There's also an _Apply Golden_ feature available.  Let's say this code change wasn't an accident, but is a change we intended to make.  That means that the _golden image_ is actually the incorrect image now, and the new _test image_ should be used as the golden going forward.  We can click the Apply Golden button to save the test image as the golden, without the need to re-run `testophobia -g`.

When you're done using the viewer, close your browser tab and Ctrl+C your terminal. 

👉&nbsp;&nbsp;&nbsp;[Part 5](https://github.com/testophobia/testophobia/wiki/Tutorial:-5---Test-actions) - Test Actions