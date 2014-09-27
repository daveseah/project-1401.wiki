[durandal]:http://durandaljs.com
[yeoman]:http://yeoman.io/
[mimosa]:http://mimosa.io
[express]:http://expressjs.com/
[coffee]:http://coffeescript.org/
[handlebars]:http://handlebarsjs.com/
[require]:http://requirejs.org/
[mvc]:http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller
[mvvm]:http://en.wikipedia.org/wiki/Model_View_ViewModel
[databind]:http://en.wikipedia.org/wiki/Data_binding
[ko]:http://knockoutjs.com/

## Mimosa Flow of Control

Whenever I dig into new code, the first question on my mind is "where does code execution start?". The Project 1401 Repo is a DurandalJS-based web app that's built with the MimosaJS development tool; I'll list the startup sequence right up to the point where the game engine code actually gets control.

### Directory Organization

The 1401 repo contains a directory called `buildsys`, which is where you should cd into to run the `mimosa` commands. From here on, I'll refer to pathnames and directories relative to `buildsys`. For example, if I mention the directory `/assets`, that's really in `project-1401/buildsys/assets`. 

### Run the Code

I'm assuming you've already successfully compiled and run the project by cd'ing to the project directory in Terminal, typing `mimosa watch -s` and then opening `http://localhost:3000` in Chrome. If you see the tabbed Durandal interface pop-up in the browser, you're good! The `-s` option can be written as `--server` also; it tells `mimosa watch` to spawn a NodeJS server by loading the `server.js` file.

### Code Startup Sequence

#### 1. Serving HTML to Web Browser

We ran the project by using `mimosa watch -s`, which uses Mimosa's own web server in the file `server.js`, located in the project root. This is Javascript that is loaded and executed by Node under Mimosa's control to listen for web browser connections on port 3000. This server leverages the popular [Express][express] web app server package, which implements a lot of useful functions that Node doesn't have built-in. The configuration for Express is actually the entire contents of `mimosa-config.coffee` on Javascript object form. This file is written in [CoffeeScript][coffee], which is essentially a simplified way of writing JSON-style object definitions by eliminating all the brackets in favor of using indents. The result is a cleaner, easier-to-edit file.

Anyway, `server.js` is configured to map the `/` location (which corresponds to `http://localhost/:3000`) to a file called `index`. The source of this file is located at `views/index.hbs`, which is processed by a view template engine defined in the `mimosa-config.coffee` file and set programmatically in `server.js` at the top. The view template engine is a bit of code that converts a template (in this case, a [Handlebars][handlebars] template with file extention `.hbs`) into html, which is then delivered straight to your web browser by Node. There is no static HTML file produced and served, as you might expect with an Apache-based server app. 

Once the HTML is loaded by the web browser, code execution continues purely in Javascript.

#### 2. Browser Code Startup

If you look at the contents of `views/index.hbs`, you'll see a lot of familiar HTML with the exception of a few `{{ }}` template tags (the eponymous "handlebars" of the view template engine). The key elements as far as code execution is concerned are:

* The `<div id='applicationHost'>`, which will be loaded with a Durandal View by later code.
* The `{{^optimize}}` tags, which generate script loading tags to use `require.js` to load a file located at `/javascripts/apps/main.js`. This is where code execution continues.

You'll see some other script tags, but they are not related to running our code. But if you're curious, the `{{#reload}}` tag is related to the "live reload" feature in Mimosa, and the `{{#optimize}}` tag is related to loading an optimized version of Javascript that's generated with `mimosa --optimize`. For development purposes, we aren't going to be using the optimized output because we WANT to keep all our files separate. This is helpful for debugging in Chrome, which we'll get into later.

Getting back to code execution, it continues in `/javascripts/app/main.js`. You may have noticed that there are TWO locations where this file exists. The one you want is in `/assets/apps/javascript/main.js`. If Mimosa is running (e.g. `mimosa watch -s`), it will notice your edit and copy/process the file to the `public` directory, which is the directory that our development Node server is actually serving files from. Remember: **edit the files in `/assets`, not `/public`.**

At this point, Mimosa has served the `index.hbs` and linked files to your web browser. The next piece of our code to run is in `/assets/apps/javascript/main.js`, though technically it is the **RequireJS** library that handles that for us.

&raquo; NEXT: [BASICS: DURANDAL](https://github.com/daveseah/project-1401/wiki/Basics:Durandal)