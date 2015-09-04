## Quick Installation

You must have Git, NodeJS, and Mimosa installed. For the purposes of these instructions, the path `/my_code_folder` is the example directory where we'll put the source code; replace that with your own directory (for example, mine is `~dseah/dev/`). You will need to be connected to the Internet, because Node and Mimosa download dependencies from other repositories.

Here's a [5 minute installation video on YouTube](https://www.youtube.com/watch?v=2QaUS15kGbU) that walks through the process of setting up a fresh Mac running OS X Yosemite, from installing Homebrew to pulling the repo and running it. 


#### Install Git, NodeJS, Mimosa

You need to install **Git** and **NodeJS**, if you don't have them already. Use a package manager or downloader. 

* On MacOS, I used [homebrew](http://brew.sh/) to install NodeJS. Homebrew requires installing the [xcode command line tools](https://developer.apple.com/library/ios/technotes/tn2339/_index.html), which gives you Git as well.
* On Windows, you can download the separate installers for Git and NodeJS. 
* Once Git and NodeJS are installed, open a terminal window (powershell on windows), and install Mimosa by typing `npm install -g mimosa`. It may take a while for this to install from the Internet during peak hours, so be patient.

#### Clone the Project 1401 Github Repo

* When Mimosa has installed correctly, `cd /my_code_folder`, then `git clone https://github.com/daveseah/project-1401.git`. This will pull all the current repo files into a directory called `/my_code_folder/project-1401`.

#### Build the Project and Run

The project-1401 directory has a folder called `build` that has all the source files. We have to do some one-time initialization that will pull Node modules and Javascript modules from the Internet.

* `cd project-1401/build` 
* Initialize Mimosa with `npm install`. This grabs the Node modules using the Node Package Manager (npm), as specified by the `package.json` config file.
* Install local Javascript packages with `mimosa build`. This grabs the Javascript client libraries using Mimosa-Bower, as specified by the `bower.json` config file.
* If everything seemed to work, type `mimosa watch -s` and then open Chrome to **http://localhost:3000**, on the same machine you installed Project 1401.

#### Forking the Project

If you want to build something on top of 1401, fork the project. If you add new code modules, I suggest putting them in a new subdirectory under `assets/javascript` so you can do a clean upstream fetch by [following these instructions](https://help.github.com/articles/syncing-a-fork/). 

#### Additional Documentation

The [Project 1401 Wiki](https://github.com/daveseah/project-1401/wiki) on GitHub contains my working documentation. My goal is to make this very clear to the intermediate-level programmer who wants to understand the concepts that drive the system design. 

There is not a lot of online material that details the birth of a video game architecture from the ground-up, so I've decided to share it. If you find anything unclear, let me know!

