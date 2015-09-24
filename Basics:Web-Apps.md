[mimosa]:http://mimosa.io/
[durandal]:http://durandaljs.com/
[node]:http://nodejs.org/
[bower]:http://bower.io/

This section is for intermediate-level developers who are new to web application development, describing how the tools fit together. Let's start by defining what it is we're making: a web application that happens to be a game.

Project 1401 is what's known as a "single page web application". HTML5/CSS provides the means to create and display graphical elements, and Javascript is used to manipulate their properties and react to user input. 
Project 1401 is an HTML5/Javascript video game that runs in a web browser. In Project 1401 our source code is comprised of:

* a single HTML5 document called `index.hbs` that loads everything
* a few HTML5 document fragments, which are loaded as "views" in the web application
* a whole lot of Javascript, both our own code and third-party libraries
* related assets such as sprite sheets, sound files, etc

Project 1401 uses a "web application framework" called Durandal that provides conventions for how all these kinds of assets are organized. 

#### File Locations

As in traditional development environments, these sources are read from the source directories and compiled into runnable code that are stored in an output directory.

In Project 1401, the actual project working directory is located in a subfolder called `build`. The root level of the repo is for storing project metadata like README.MD and LICENSE.MD. I also store my SublimeText project and workspace files there; they are ignored by the `.gitignore` file.

The source code and related assets are contained in a folder inside it called `assets`, and it is all magically copied to the `public` directory in a form that can be readily served by the NodeJS web server to the destination web browser.

While it's possible to just edit an index.html file and load scripts via the `script` tag, modern web development makes use of many template-driven source files and javascript libraries, each with its own set of dependencies. Project 1401 uses such a build tool called [Mimosa][mimosa], which itself is built using [NodeJS][node]. These are both command-line tools that do a lot of behind-the-scenes work.

&raquo; NEXT: [BASICS: TOOLS](https://github.com/daveseah/project-1401/wiki/Basics:Tools)


