These are the major commits/changes to Project 1401

* 0923-2014 - Initial commit of Mimosa + Durandal framework, customized with Project 1401. Added key game lifecycle concepts (load, init, loop, timestep), added some Javascript embellishments.

* 0219-2015 - Refactoring the ports of SYSLOOP and RENDERER, two manager modules. When I had written the renderer before, I didn't have a good grasp of how to manage the different coordinate systems (there are three: browser, webgl/screen, and world). Also, it was a mess. Ported/cleaned-up Visual and Viewport managers. Ported/cleaned-up ProtoPiece and Piece classes. Created MovingPiece stub. Added module and object inspection functions to help with documentation.

* 0228-2015 - Completed refactor of main system startup and game step, confirmed operation. Updated documentation...woot!

* 0304-2015 - Add rotation for sprites. Add infinite starfield. Add 2d camera and starfield position tracking

* 0310-2015 - Add MovingPiece class. Add PhysicsJS-driven sim step. Add rudimentary keyboard controls.

* 0312-2015 - Add platform graphics tests. Learned how to package and deploy to Heroku.

