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

## Durandal Flow of Control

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

Anyway, code execution continues in `/javascripts/app/main.js`, but you may have seen that there are TWO locations where this file exists. The one you want is in `/assets/apps/javascript/main.js`. If Mimosa is running (e.g. `mimosa watch -s`), it will notice your edit and copy/process the file to the `public` directory, which is the directory that our development Node server is actually serving files from. Remember: **edit the files in `/assets`, not `/public`.**

#### 3. Durandal Code Startup

Back in `index.hbs`, the line that loads and runs `/assets/javascripts/app/main.js` looks like this:
~~~
<script src="/javascripts/vendor/requirejs/require.js" data-main="/javascripts/app/main.js"></script>
~~~
The actual script being loaded is `require.js`, which is told to load our `main.js` file. [RequireJS][require] is a really important Javascript script because it allows us to write in modular Javascript easily. It basically manages the load order of multiple scripts, including ones that are defined using a "modular format". The upshot of this is that you can have separate Javascript files for each "module" your define, and let RequireJS manage the correct order of loading for you. Otherwise, you would have to write messy synchronous loaders. 

So let's look at `main.js`. Remember that this line refers to the files in `/public`, which is the webserver's document root and is automatically maintained for you by Mimosa. In practice you can assume that the files in `/public` are the same as the files in `/assets` because Mimosa is copying them for you behind-the-scenes. Therefore, we'll load `/assets/javascripts/app/main.js` into our text editor and have a look. Here's a commented version of mine:

~~~ javascript
/*/ Dave says:
    The 'config' property defines short names for long script paths that are used by the
    Durandal framework AND obey requireJS's module conventions. The 'shim' property defines
    short names and dependencies for scripts that DO NOT obey requireJS module conventions.
/*/
requirejs.config({
    paths: {
        'text': '../vendor/requirejs-text/text',
        'knockout': '../vendor/knockout.js/knockout',
        'jquery': '../vendor/jquery/jquery',
        'bootstrap': '../vendor/bootstrap/bootstrap',
        'durandal':'../vendor/durandal',
        'plugins' : '../vendor/durandal/plugins',
        'transitions' : '../vendor/durandal/transitions'
    },
    shim: {
        'bootstrap': {
            deps: ['jquery'],
            exports: 'jQuery'
        }
    }
});

/*/ Dave says:
    This is the beginning of code execution, beginning with the 'define' function call, which is
    part of RequireJS. It receives an anonymous function that will be executed LATER by RequireJS.
    The 'require' variable passed into the anonymous function is the RequireJS module instance,
    which is used by the following code to load still more Javascript. Every module we will create
    later will use this 'define' convention to "wrap" our module in a tidy functional scope.
/*/
define(function(require) {

/*/ Dave says:
    Durandal loads three code modules from source: app, viewLocator, and system.
    I think that the 'require.config' at the beginning of this file must have pre-loaded
    these modules before executing this function. [DOUBLECHECK]
/*/
    var app = require('durandal/app'),
        viewLocator = require('durandal/viewLocator'),
        system = require('durandal/system');

    //>>excludeStart("build", true);
    system.debug(true);
    //>>excludeEnd("build");

    app.title = '1401 Game Project';

    app.configurePlugins({
        router:true,
        dialog: true,
        widget: true
    });

/*/ Dave says:
    This is what actually starts-up Durandal, loading 'viewmodels/shell.js'
/*/
    app.start().then(function() {
        //Replace 'viewmodels' in the moduleId with 'views' to locate the view.
        //Look for partial views in a 'views' folder in the root.
        viewLocator.useConvention();

        //Show the app by setting the root view model for our application with a transition.
        app.setRoot('viewmodels/shell', 'entrance');
    });
});
~~~
Essentially, this code loads the Durandal system Javascript assets using RequireJS, and then instantiates them. At this point, the browser window is still blank. The `app.setRoot()` method will load the Javascript file that actually sets up visible navigation.

#### 4a. Durandal, Views, and ViewModels

In the previous step, `app.setRoot('viewmodels/shell', 'entrance')` starts Durandal web application rendering. To understand how code execution proceeds from here, we need to talk about how Durandal works.

Durandal is a "MVVM" framework, which is a type of interactive application architecture that came out of Microsoft's work on team-based UI development. You may have heard of "MVC", which dates back to the mid-nineties when modular user interface design was in its infancy. The idea behind both of these approaches is to separate the code that handles display from the code that manages data, so you don't end up with unmaintainable crap. As you might imagine, there are lots of opinions on the best way to "separate presentation from logic". MVC, or [Model-View-Controller][mvc], is the general idea that is probably most widely-recognized by programmers, and is implemented in wildly varying ways based on one's notion of what "controllers" do versus "views"; the line can be quite blurry. MVVM, or [Model-View-ViewModel][mvvm], is a variant of MVC that makes the copying of data between the View and the Model more automatic through the use of human-readable labels rather than directly writing code; this is the general premise of [data binding][databind]. The automatic part happens because there is a magic code mechanism that is doing the copying for you behind-the-scenes. The advantage is that you can make View modifications accessible to non-programmers; all they are doing is typing in labels where they want the data to appear. In a traditional MVC approach, by comparison, a programmer would have to plug-in the new values and recompile the code before the user interface designer could see anything, and there would have to be significant communication, which is bad for productivity. Of course, there are ways that the programmer could implement their own version of data binding, as many have done for years and years. It's not a new idea by any means.

Anyway, Durandal has the notion of a **route**, which is just part of the app's URL like `http://localhost:3000/myroute`, where **`myroute`** is the actual route portion. 

Instead of loading an HTML page though, Durandal parses the route information out of the URL and uses it to load a corresponding **View** and **ViewModel.** The View is just a fragment of good 'ole HTML; it's not a stand-alone HTML document, but a chunk of HTML code. The ViewModel is a bit of modular Javascript that is used to store data that can be rendered by the View through data binding. 

As a practical example, the route `myroute` is used by Durandal to load a View called `myroute.html` into the web browser and then running code defined in the ViewModel file called `myroute.js`. Durandal "composites" the View's HTML into a DIV inside the `applicationId` DIV in the `index.hbs` file and updates the navigation bar. It then calls one of several pre-defined methods that are defined in the ViewModel file. Data binding is handled by [KnockoutJS][ko], a clever Javascript library that can make the connection between special attributes in the View's HTML with like-named Javascript objects in the ViewModel's code without you having to write a single update handler.  

This is super cool and very powerful, but ironically we don't really use it in Project 1401. It's just part of the framework we have to deal with when determining where to insert our OWN code. That's the next section.

#### 4b. Durandal Code Execution within a ViewModel


