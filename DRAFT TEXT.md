(this is draft documentation that will get merged into its own section when it's ready)

[mimosa]:http://mimosa.io/
[durandal]:http://durandaljs.com/
[node]:http://nodejs.org/
[bower]:http://bower.io/

intent: notes on how Mimosa/Durandal works.
assume that Node and Git are already installed on system
work out visual studio instructions someday

## Development Environment Overview

If you're an experienced developer but are new to web development like me, you may find this section helpful in understanding how the tools fit together.

Project 1401 is an HTML5/Javascript video game that runs in a web browser. Like any content viewed in a web browser, there is a single HTML page that defines the layout of elements on the page and any included media elements. It is the same for Project 1401; our source code is comprised of:

* a single HTML5 document called index.hbs that loads everything
* a few HTML5 document fragments, which are loaded as "views" in the web application
* a whole lot of Javascript, both our own code and third-party libraries
* related assets such as sprite sheets, sound files, etc

As in traditional development environments, these sources are read from the source directories and compiled into runnable code that are stored in an output directory. In Project 1401, the source code and related assets are contained in a folder called `assets`, and it is all magically copied to the `public` directory in a form that can be readily served by the NodeJS web server to the destination web browser.

While it's possible to just edit an index.html file and load scripts via the <script> tag, modern web development makes use of many template-driven source files and javascript libraries, each with its own set of dependencies. Project 1401 uses such a build tool called [Mimosa][mimosa], which itself is built using [NodeJS][node]. These are both command-line tools that do a lot of behind-the-scenes work.

I think it's helpful to understand what each tool does, and how it fits into the development tool chain. Keep in mind that all these tools are run from the command line.

**Your Project Folder**
: In general, all the source and compiled assets are stored in a single directory which we'll call the "local folder". When issuing commands in the terminal window, you'll want your current working folder to be the local folder, otherwise your development tools will not work. There are several hidden folders in the local folder that your development tools will look for. 

**NodeJS (aka Node)**
: Node is often described as a web server that, like Apache, listens to a port for http requests and serves http responses. Its huge advantage is that instead of using a giant configuration file like httpd.conf, you instead write little programs in Javascript that Node loads and executes. Node has a lot of pre-built packages that implement the code you need to write a web server in a few lines of Javascript, and its very efficient at handling requests. For Project 1401, there is a small file called `server.js` that implements the web server that runs our project. But Node can do more than run a web server. It can be used as a general purpose utility that automates all kinds of things for us; it essentially allows us to **write system software using Javascript**. This makes it popular as a platform for development tools.

**Node Package Manager (aka NPM)**
: Node has a lot of software libraries available for it. Instead of manually downloading, installing, and configuring libraries, NPM does this for you. You can install a Node module locally or globally, and this is an important distinction to make. System tools are generally installed globally (e.g. `npm install -g mimosa`) in a system directory. Libraries intended for a single project are installed to the project directory (e.g. `npm install leapjs`). 

**The Mimosa Build Tool (aka Mimosa)**
: Mimosa is a web application development tool written in Node. It manages several tedious development tasks peculiar to Javascript development, such as copying files from the assets directory to the public directory, launching the development web server, reloading the browser automatically when a source file changes, and scanning for Javascript errors. You can read more about it on the [Mimosa][mimosa] website; from this point forward I'll just mention how it works as needed. It's worth mentioning that there are other build tools that do similar things, albeit with different workflow. CodeKit is a good example of a GUI-based approach to this toolchain. Yeoman is another very popular tool and operates very similarly.

When you clone the Project 1401 repository, all the directories and configuration for the Mimosa project has bee already set up for easy setup. The repository contains only the necessary configuration and source files for compiling Project 1401 through Mimosa; the first time you initiate the build process, all dependent libraries will be downloaded over the internet via package management. This is really cool. 

It's worth mentioning that there are several kinds of dependencies loaded by several different package managers. A package manager is a utility program that you use to load a code library. It's smart enough to know what libraries are dependent on, and will also load the dependencies for you. This makes it very easy to try out new code libraries with just a single command. 

There are two types of packages in Project 1401, each with its own package manager.

* Mimosa is a program written for Node, and has a number of dependent Node modules that are defined in `package.json` in the root of the project folder under `dependencies`. Mimosa itself has additional modules that are configured in its `mimosa-coffee.config` file, and listed as `devDepencies` in the `package.json` file as well. The Node Package Manager (npm) looks in the package.json file and checks the `node_modules` directory to see if everything is there, loading missing modules as needed. This is done with a single command: `npm install`. This takes care of the server-side dependencies for (1) the node web server and (2) mimosa's own tools.

* Project 1401 itself uses several browser-side Javascript libraries such as jQuery, ThreeJS, and DurandalJS. There is a different package manager called [bower][bower] that keeps track of all these libraries. Mimosa has its own version of bower bundled into it, so when you run `mimosa build` for the first time, it will execute bower and download all your Javascript libraries to the `assets/javascripts/vendor` folder for you. The bower dependencies are defined in the `bower.json` file.

[DOUBLECHECK] When **adding a new module**, you generally use a package manager to load it for you and update the corresponding dependencies file. For a node module, which you would need when extending the Node server or adding a Mimosa build-tool component, that file is always `package.json` and you would add the module using `npm install <modulename> --save`. If you are trying out a new Javascript library in the web brower, you would use the `mimosa:bower install <packagename> --save`. The `--save` parameter tells the package tool to update the `package.json` or `bower.json` file for you. 



