All the client-side Javascript code is located in the `assets/javascript` folder. There are five distinct directories:

* **1401** - the game system  
* **1401-games** - games that use the game system
* **app** - the Durandal web application framework
* **vendor** - client-side (browser) Javascript libraries, managed by Mimosa's copy of Bower
* **vendor-shimmed** - unmanaged javascript files that are not suitable for management by Bower

In other words, the **1401** directory is where the system-level code lives, and **1401-games** is where we write the actual game code. Right now there is a demo game (really my test platform) that is in `1401-games/demo`.

## Game Concept in Brief

The basic concept of a 1401 game is that it manages "pieces", which is the notion of a "thing you can manipulate in the game". Pieces are properties and methods that model their role and powers in addition to physical characteristics like location. Pieces have a special property called a "visual", which is that piece's visual representation on the screen. For a visual to be displayed, it has to be added to the "renderer", which maintains a list of every visual that needs to be displayed. The renderer not only has the list of all the piece visuals, but also visuals that are associated with the background, non-interactive props in the world. The renderer has a three-dimension coordinate space that can be viewed in either 2D or 3D modes. 

Pieces and Visuals are created at the start of a game session, and they are updated 30 frames per second. By modifying properties like position each frame, animation is achieved. 

There are a lot of things to keep track of every frame, so 1401 is designed to take care of as much tedium as possible so you can focus on making pieces, visuals with the code that makes them do interesting stuff.

#### 1401 Files 

Unless you are adding new features or fixing old bugs, you are not going to be spending much time in the 1401 folder. This is our "game operating system", providing the tools upon which you can build your game in the '1401-games' directory.
~~~
    1401/
    ├── settings.js . . . . . . . . . . global settings
    └── master.js . . . . . . . . . . . master controller

    └── common/ . . . . . . . . . . . . shared 1401 media assets
        └── default-visual.png

    └── js-extend/  . . . . . . . . . . Javascript language extensions
        ├── format.js . . . . . . . . . String text formatting
        └── oop.js  . . . . . . . . . . Object inheritance sugar

    └── objects/  . . . . . . . . . . . object constructor modules
        ├── sysloop.js  . . . . . . . . game loop helper object
        ├── viewport.js . . . . . . . . THREEJS world/camera
        │
        ├── pieces/ . . . . . . . . . . piece classes
        │   ├── protopiece.js . . . . . base piece w/ meta
        │   ├── piece.js  . . . . . . . inherit from protopiece
        │   └── movingpiece.js  . . . . inherit from piece
        │
        └── visuals/  . . . . . . . . . visual representation classes
            └── sprite.js . . . . . . . enhanced sprites

    └── system/ . . . . . . . . . . . . system services
        ├── autosystem.js . . . . . . . per-frame service update manager
        ├── debug.js  . . . . . . . . . debug/inspect services
        ├── piecefactory.js . . . . . . piece manager
        ├── renderer.js . . . . . . . . screen and layered drawing manager
        └── visualfactory.js  . . . . . visuals manager
~~~

#### 1401 Game Files

Currently there is just one "game" in the games folder which doesn't do much. The `game-main.js` file is always run first by 1401, as determined by the viewmodel associated with each web application tab. The viewmodel file is what determined which game directory to load. 
~~~
    1401-games/ . . . . . . . . . . . . games folder
    
    └── demo/ . . . . . . . . . . . . . 'demo' game, loaded by gameshell.js

        ├── game-main.js  . . . . . . . ALWAYS loaded first; master game loop

        └── tests/  . . . . . . . . . . test code modules
            ├── 01.js . . . . . . . . . included by game-main
            └── 02.js . . . . . . . . . included by game-main
        
        └── resources/  . . . . . . . . game media assets
            ├── bg.png
            ├── crixa.png
            ├── hk1.png
            └── lbug.png
~~~

#### Durandal Web Application Files

If you need to add another game tab, you need to do a few things:
* copy `gameshell.js` and `gameshell.html`, renaming them to what you want. Let's make them called `newgame.js` and `newgame.html`
* edit `shell.js` to add your new viewmodel file, `newgame.js`, to the navigation
* create a new directory in `1401-games` called `newgame`, and copy `game-main.js` into it. 
* edit `newgame.js` MASTER.Start() to load `newgame`

If you need to add additional javascript libraries, you would also modify the `main.js` file and add your new paths to the requireJS initialization, after using `mimosa bower:install` on a package (or possibly just dumping it into `vendor-shimmed` yourself). 
~~~ 
    app/
    ├── main.js . . . . . . . . . . . . loaded by index.html, set paths
     
    └── viewmodels/ . . . . . . . . . . defines app code for each tab
        ├── shell.js  . . . . . . . . . sets navigation tabs in webapp
        ├── gameshell.js  . . . . . . . app code for game app
        └── welcome.js  . . . . . . . . app code for welcome screen
     
    └── views/  . . . . . . . . . . . . defines HTML for each tab
        ├── shell.html  . . . . . . . . html navigation at top
        ├── gameshell.html  . . . . . . html for contents of game tab
        └── welcome.html  . . . . . . . html for contents of welcome tab
~~~

#### Vendor Libraries

The game system is built on top of MANY Javascript libraries. You can see the list of installed libraries by looking at `project-1401/build/package.json`, which is the list of libraries loaded by the Bower package manager. The neat thing about Bower is that you don't have to go out and download all these packages manually; Bower will install them for you! This makes the installation easy while keeping the size down of the Github repository.

Here's a partial list of some of the libraries used in 1401:
* Bootstrap - a responsive HTML/CSS framework
* Knockout - a slick databinding library for HTML
* RequireJS - a Javascript module management system
* ThreeJS - a slick WebGL 3D graphics system

You will note there are two libraries, `vendor` and `vendor-shimmed`. The `vendor` directory is managed by Bower, and the other is managed by me. In some cases Bower doesn't do a great job of downloading and using a particular library. This is especially the case if that library was not written as a module. ThreeJS is a good example of that, so I copied it to `vendor-shimmed` and committed that specific version to the repository. 
~~~
    vendor/ . . . . . . . . . Bower-managed libraries (not in repo)
    vendor-shimmed/ . . . . . Manually-managed libraries (saved in repo)
~~~