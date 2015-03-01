The game system source code for the system is located in `assets/javascript/1401`, at the same level of the `app` directory which houses the essential Durandal framework files. 

The critical startup file is `1401/master.js` (MASTER), which is loaded by the Durandal Viewmodel in `assets/javascript/app/viewmodels/gameshell.js`. After the HTML has finished rendering, `MASTER.Start()` is called to load a specific game module.

Game modules are stored in a different path as `assets/javascript/1401-games`. This directory contains the "games", which are in subdirectories. MASTER loads the file `game-main.js`(GAMEMAIN) inside the subdirectory. 

As an example, the game module `demo` is located in `assets/javascript/1401-games/demo/`, which contains the following files:
~~~
demo/
  resources/        - media resources used by demo game
    bg.png          - background image for the viewport
    crixa.png       - spaceship spritesheet, pointing right
    hk1.png         - spaceship spritesheet, pointing right
    lbug.png        - spaceship spritesheet, pointing right
  game-main.js      - game code entry point, loaded by MASTER
  test01.js         - game submodule, loaded by GAMEMAIN
~~~

After `gaim-main.js` is loaded by MASTER, the game loop is started with a series of event calls. See [Game Loop](/daveseah/project-1401/wiki/System:Game-Loop) for the details.

~~~
    1401/
    ├── settings.js
    └── master.js . . . . . . . . . . . (4) load demo/game-main

    └── common/
        └── default-visual.png

    └── js-extend/
        ├── format.js
        └── oop.js

    └── objects/
        ├── sysloop.js
        ├── viewport.js
        │
        ├── pieces/
        │   ├── movingpiece.js
        │   ├── piece.js
        │   └── protopiece.js
        │
        └── visuals/
            └── sprite.js

    └── system/
        ├── autosystem.js
        ├── debug.js
        ├── piecefactory.js
        ├── renderer.js
        └── visualfactory.js


    1401-games/
    └── demo/

        ├── game-main.js  . . . . . . . (5) GAME START
        └── test01.js
        
        └── resources/
            ├── bg.png
            ├── crixa.png
            ├── hk1.png
            └── lbug.png

    app/
    ├── main.js . . . . . . . . . . . . (1) load shell.js
     
    └── viewmodels/
        ├── gameshell.js  . . . . . . . (3) load master.js
        ├── shell.js  . . . . . . . . . (2) set tab navigation
        └── welcome.js
     
    └── views/
        ├── gameshell.html
        ├── shell.html
        └── welcome.html
~~~