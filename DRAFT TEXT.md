(this is draft documentation that will get merged into its own section when it's ready)

[mimosa]:http://mimosa.io/
[durandal]:http://durandaljs.com/
[node]:http://nodejs.org/

## Framework

intent: notes on how Mimosa/Durandal works.
assume that Node and Git are already installed on system
work out visual studio instructions someday

Project 1401 is an HTML5/Javascript video game. Our source code is comprised of:

* a single HTML5 document called index.hbs that loads everything
* a few HTML5 document fragments, which are loaded as "views" in the web application
* a whole lot of Javascript, both our own code and third-party libraries
* related assets such as sprite sheets, sound files, etc

The source code and related assets are contained in a folder called `assets`, and it is all magically copied to the `public` directory in a form that can be readily run by the NodeJS web server.

Some basic concepts:

**NodeJS (aka Node)**
: Node is often described as a web server that, like Apache, listens to a port for http requests and serves http responses. Its huge advantage is that instead of using a giant configuration file, you write little programs in Javascript that Node executes. Node has a lot of pre-built packages that implement the code you need to write a web server in a few lines of Javascript, and its very efficient at handling requests. For Project 1401, there is a small file called `server.js` that implements the web server that runs our project. It's very basic, but it can be extended with our own code. But Node can do more than run a web server. It can be used as a general purpose utility that automates all kinds of things for us; it essentially allows us to write system software using Javascript, which includes development tools.

**Node Package Manager (aka NPM)**
: Node has a lot of software libraries available for it. Instead of downloading these libraries manually and copying them into a special folder somewhere, we use NPM to download and install them automatically into the current directory OR globally. This is an important distinction to make. System tools are generally installed globally (e.g. `npm install -g mimosa`). Libraries intended for a single project are installed to the current working directory (e.g. `npm install leapjs`). 

**The Mimosa Build Tool (aka Mimosa)**
: Mimosa is a web application development tool written in Node. It manages several tedious development tasks peculiar to Javascript development, such as copying files from the assets directory to the public directory, launching the development web server, reloading the browser automatically when a source file changes, and scanning for Javascript errors. Generally


Project 1401 is being developed using the [Mimosa][mimosa] build tool. It uses [NodeJS][node]

