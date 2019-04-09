Let's add some more actions to our page.  The next one we might add is a __hover__ action on the submit button (since that changes the text to an icon, but only on desktop).  We'll add a delay so that the animation has time to finish before we take the screenshot:

```javascript
...
    {
      "description": "Hover the send button to see the hover state",
      "type": "hover",
      "target": ".contact-form .btn-send",
      "delay": 400,
      "excludeDimensions": ["mobile"]
    }
...
```

Ok, cool.  Now, we have the form itself, which has some basic field validation built in.  Let's add a __click__ action to attempt to submit the form (and confirm the validation rejects the submission) and then add a __input__ action to set the value into the textbox.  We'll do this for each of the controls, adding a small delay after the click action, to make sure that the validation error tooltip has time to animate in:

```javascript
...
    {
      "description": "Click the send button to see the first validation error",
      "type": "click",
      "target": ".contact-form .btn-send",
      "delay": 400
    },
    {
      "description": "Enter the name",
      "type": "input",
      "target": ".contact-form input[name=\"name\"]",
      "value": "Testy Phobia"
    },
    {
      "description": "Click the send button to see the second validation error",
      "type": "click",
      "target": ".contact-form .btn-send",
      "delay": 400
    },
    {
      "description": "Enter the email",
      "type": "input",
      "target": ".contact-form input[name=\"email\"]",
      "value": "testy@phobia"
    },
    {
      "description": "Click the send button to see the third validation error",
      "type": "click",
      "target": ".contact-form .btn-send",
      "delay": 400
    },
    {
      "description": "Enter the subject",
      "type": "input",
      "target": ".contact-form input[name=\"subject\"]",
      "value": "This is the subject of the request."
    },
    {
      "description": "Click the send button to see the last validation error",
      "type": "click",
      "target": ".contact-form .btn-send",
      "delay": 400
    },
    {
      "description": "Enter the Message",
      "type": "input",
      "target": ".contact-form textarea[name=\"message\"]",
      "value": "This is the main body of the request."
    },
    {
      "description": "Click the send button",
      "type": "click",
      "target": ".contact-form .btn-send",
      "delay": 400
    }
...
``` 

Let's generate these new goldens, and then take one last look at the Viewer to confirm they look ok:

<img width="664" height="731" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-6-1.gif">
<br/><br/>

👉&nbsp;&nbsp;&nbsp;[Part 7](https://github.com/testophobia/testophobia/wiki/Tutorial:-7---Recorder) - Testophobia Recorder
