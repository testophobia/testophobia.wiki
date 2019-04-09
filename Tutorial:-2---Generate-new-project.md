At this point, we have our __site__ folder and that's about it.

```bash
> ls
site
```

So, the first thing we need to do is create a new Testophobia project by generating a config file.  You can do this using the `testophobia -i` command.  Just follow the prompts:

<img width="656" height="294" src="https://github.com/testophobia/testophobia/wiki/img/tutorial-2-1.gif">
<br/><br/>

We choose _config_ to generate a new Testophobia config file, set the base url to wherever we host the site<sup>\*</sup>, the image type we want to generate, and the path where our tests files will live.  A __testophobia.config.js__ file is generated in your current working directory.
<br/><br/>

<sup>\* I'm running the site on _localhost_ on port _8080_ in another tab using [http-server](https://www.npmjs.com/package/http-server), but feel free to use whatever web server you wish to serve the content of the __site__ folder.</sup>

👉&nbsp;&nbsp;&nbsp;[Part 3](https://github.com/testophobia/testophobia/wiki/Tutorial:-3---Your-first-test) - Creating your first test
