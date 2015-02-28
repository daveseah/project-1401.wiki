## Game Loading Bootstrap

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

## Game Startup Events

There is a very specific set of startup events issued by MASTER to GAMEMAIN:

* `Connect (vmodel)` - An instance of the Durandal application viewmodel (the instance of `gameshell.js`, in this case) is passed. The viewmodel is useful if you need to modify the application framework itself or access any of its variables. The viewmodel will eventually be the interface to network services.
* `Initialize ()` - Initialize datastructures that don't require knowledge from any other modules. You can populate the datastructures in the following phases
* `LoadAssets ()` - Load any media assets. Must return a Promise object so MASTER will know when to go to `Construct()`. MASTER will wait until all modules report all assets are completely loaded (TO BE IMPLEMENTED)
* `Construct ()` - Create objects. This is where you would populate your key datastructures, create pieces and visuals, and so on.
* `Start ( time_ms )` - Place and position pieces, visuals, objects, ready to run! It is safe to communicate with dependent modules at this time.

This order of events is designed to prevent surprises.

**Using the SYSLOOP helper object to manage system events**

The helper object `1401/objects/sysloop.js` (SYSLOOP) is used to create modules that receive game-startup and game-update events so you don't have to type a lot of boilerplate code for every module you create. 

There are two ways to use SYSLOOP.

GAMEMAIN uses SYSLOOP to create its module definition using the call `var MAIN = SYSLOOP.InitializeGame('name of game')`, which does two things:
* Creates an instance of a SYSLOOP object, which defines all the major game and runtime events with methods to manage them.
* Sets the instance as the "master loop" which receives a special event called `GameStep`. Only one instance of SYSLOOP is allowed to be the master loop.

Submodules can be created using a call like `var SUBMOD = SYSLOOP.New('name of submodule')`. This does the following:
* creates SUBMOD, an instance of SYSLOOP.
* saves the new instance to a list of all active SYSLOOPs, which are called automatically by MASTER at the right time.

Submodules created with SYSLOOP are called automatically *before* the main module GAMEMAIN is called. For example, during the `Initialize` event:
* MASTER calls `SYSLOOP.InitializeAll()`
* `InitializeAll()` iterates over its list of SYSLOOP modules, calling `SYSLOOP.Initialize()` on each.
* `InitializeAll()` then calls `GAMEMAIN.Initialize()`

ASIDE: The reason for this order is that it's easy for a module to call its dependent modules, but not so easy for dependent modules to call its parent. To avoid cross-depencies, the convention I've chosen is to assume that dependent modules (managers, essentially) "do their thing" independently, and then GAMEMAIN can inspect them and decide what to do. GAMEMAIN is the boss, and submodules are minions. The submodules can have their own submodules too. If a submodule needs information from another module, GAMEMAIN must make it available in a global module.

**Registering to receive Game Startup Events**

When a new SYSLOOP instance is created, you need to tell it what events you want to receive by calling `SYSLOOP.SetHandler( eventName, handlerFunction )`. You don't have to hook all the events, so just use the ones you need. 

## Game Runtime Events

After the game has fully initialized, the `GameStep` event is issued to GAMEMAIN periodically. This is a **special event** that only Main Game SYSLOOP receives. GAMEMAIN is responsible for the special chore of managing everything that happens in a single game step. The following events are defined in SYSLOOP, and they should be called in the order presented in `GAMEMAIN.GameStep()`:

* `GetInput` - read player inputs (key, mouse) or other control inputs
* `Update` - update internal properties and instrumentation
* `Think` - AI processing time, making use of information from `GetInput` and `Update`, to set the *intention* of what to do.
* `OverThink` - AI processing time, overriding decisions made in `Think` as necessary
* `Execute` - AI interprets the intentions set in `Think` and `OverThink`, then executes the actual commands

A complexity is that there is a distinction between Pieces and Managers that can override Pieces, so the actual `GAMEMAIN.GameStep()` looks more like this:
~~~ javascript
// 	Code fragment from demo/game-main.js
//	The following two lines of code were issued during module definition!
//
//	var GAME = SYSLOOP.InitializeGame ( 'Demo' );
//	GAME.SetHandler ( 'GameStep', API_GameStep );

	function API_GameStep ( ms ) {

		/* put branching game pause control here */
		/* put branching game logic here */

/******	STEP BEGIN ***********************************************************/
		SYSLOOP.GetInputAll(ms);		// read control input state
		/* put physics step here */
		SYSLOOP.PiecesUpdate (ms);		// all pieces update
		SYSLOOP.ModulesUpdate (ms);		// modules update (us included)
		SYSLOOP.ModulesThink (ms);		// modules AI think (us included)
		SYSLOOP.PiecesThink (ms);		// all pieces think
		SYSLOOP.ModulesOverThink (ms);	// modules AI override (us included)
		SYSLOOP.PiecesExecute (ms);		// all pieces execute
		SYSLOOP.ModulesExecute (ms);	// modules AI execute (us included)
		/* put ui updates here */
/******	STEP END *************************************************************/

	}
~~~
By default, a new SYSLOOP object disables `Input, Update,` and `AI` events. After you use `SetHandler( eventName, handlerFunction )` on your instance of SYSLOOP, you also have to call one of the following methods:
~~~ javascript
// 	assume this submodule was defined with:
// 	var TEST = SYSLOOP.New('MyTestModule');

	TEST.EnableUpdate (true);
	TEST.EnableInput (true);
	TEST.EnableAI (true);
~~~

The SYSLOOP object will try to detect when you have defined a handler but haven't enabled a particular set of events, emitting an error to the console.