[step]:http://www.nsf.gov/awardsearch/showAward?AWD_ID=1323767
[inq]:http://www.inquirium.net/

Here are the [Installation Instructions](https://github.com/daveseah/project-1401/wiki/Installation)

## About the Project

The technical goal of this project is two-fold:

* Make a small video game using Javascript, HTML5.
* Document the process, tools, and methodology that goes into it.

## Platform Information

I've chosen standard plugin-free technologies that I think are cleanly-architected and well-documented. 

* The web client is Javascript EC5 and HTML5 structured within Durandal, a modular MVVM web application framework. Durandal uses KnockoutJS, Bootstrap (2.3.2), and Handlebars for its underlying technology. More importantly, it uses RequireJS to enable modular development. 
* The build environment is MimosaJS, which is built on NodeJS and NPM. The development webserver is implemented in Node using Express. Git and Bower are used for source control and package management. 

Although I'm using OS X, this project should also build on Linux and Windows. I've tested Ubuntu 12.04LTS running in a VirtualBox VM on Windows, and also Windows 8.1 64bit. I am using Chrome as my main development browser; this project is not designed for broad browser compatibility at this point in time, though I am using standards-based technology that should be stable across modern desktop browsers.


## Acknowledgements

A lot of the code is adapted from the ongoing [Science Through Technology Enhanced Play (STEP)][step] project. The education consultancy [Inquirium][inq] is developing the browser-based client for the primary investigators at UCLA and Indiana University. I am contracted as the lead developer for Inquirium for this project.

Project 1401 does not contain any of the STEP-specific material; it is a heavily-refactored version of the presentation engine and released under the permissive MIT License. The STEP code will ultimately be released as open source as well under [REMAP](https://github.com/remap/) at the conclusion of this project, so I don't think this is a problem (especially since we will probably use the refactored version for the next stage).

## About Me

I'm an interactive designer that's worked professionally with scripting environments like Director, Flash, and now Javascript. I grew up during the 8-bit era, noodling around with Applesoft and 6502 assembly language. I went to school for both computer engineering and computer graphics fine art, then worked for a few years in the video game industry in design and management roles before burning out and going freelance. One of my regrets is not having made a game that I could say was my own, so that's what Project 1401 is about.

I've never regarded myself as a hardcore developer, but I've implemented several fairly-complicated interactive educational programs using Director Lingo (ugh), Flash Actionscript V1 and V2, C#/XNA, and now Javascript. I see Project 1401 as an opportunity to consolidate my experience and improve my programming chops. I expect to make a lot of dumb mistakes and reinvent the wheel, but that is how learning happens. There is no shame in it, I say!

