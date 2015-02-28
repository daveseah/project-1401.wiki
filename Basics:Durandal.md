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

#### 3. Durandal Code Startup

Back in `index.hbs`, the critical script line is this one:
~~~
<script src="/javascripts/vendor/requirejs/require.js" 
data-main="/javascripts/app/main.js"></script>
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

Javascript code execution with the ViewModel associated with the "shell" route, as seen in this line in `main.js`:
~~~
`app.setRoot('viewmodels/shell', 'entrance')`
~~~
There are two files that are associated with this route, and Durandal magically loads these files through some behind-the-scenes magic:
~~~
    /assets/javascripts/app/viewmodels/shell.js
    /assets/javascripts/app/views/shell.html
~~~
The `shell.js` file sets up the Durandal navigation by defining routes. These show up as pretty tabs, each having its own View and ViewModel associated with it. This shell will be used to load the actual viewmodel and view files that can be navigated to in the tabbed navigation.

From this point on, the execution of code is managed by Durandal. It expects that `shell.js` returns an object that has [certain functions defined](http://durandaljs.com/documentation/Hooking-Lifecycle-Callbacks) to respond to web app events. These functions are called by Durandal when a view is loaded or removed, when it is good and ready. Shell itself then defines a routing map which specifies other modules (consisting of a viewmodel and a view) that will be loaded INSIDE the shell.

So far, our `shell.js` file defines only a single route named `welcome`. Code execution technically continues there after `welcome.js` is loaded into the browser and the view `welcome.html` has been completely rendered into the browser. **This is where we will insert our own code**, finally, by adding a new handler to our viewmodel` called `compositionComplete` that itself calls a function in our viewmodel to kick-off the whole game initialization process. That will come in the next commit to the repo.

**NOTE:** I haven't talked at all about using views and viewmodels for a traditional web application, because it's not that essential (at this point, anyway) to starting to make our game.

#### 5. Load Game and Startup

Now that Durandal is initialized, we can load the game itself. See [Game System Bootstrap](/daveseah/project-1401/wiki/System:Bootstrap).




