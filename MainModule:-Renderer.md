## Renderer Concepts

(these notes don't yet attempt to explain 3d computer graphics drawing pipeline concepts)

Renderer is a wrapper around the popular ThreeJS 3d graphics library that manages the drawing ("rendering") of graphics elements on a WebGL canvas. It specifically provides methods for managing five drawing layers ("renderpasses") containing ThreeJS objects ("visuals"). Each complete "frame" is drawn using these five layers, drawn on top of each other in order, using one of three "cameras", to display the game elements in a world, the user interface elements, and also the background screen graphic.

Here are the Renderpasses and the order they're drawn in:

1. BACKGROUND - Drawn first using the 2D BackgroundCamera 
2. WORLD - Drawn on top of BACKGROUND, this is the main "world view" of the game using the WorldCamera (can be 2D or 3D)
3. WORLD OVERLAY - Drawn on top of WORLD, useful for overlaying information graphics that use the WorldCamera
4. USER INTERFACE - Drawn on top of everything up to now, this is for 2D user interface elements, drawn using the ScreenCamera
5. OVERLAY - Drawn on top of absolutely everything, used for modal screen elements (fade outs, for example) that block all action. Uses the ScreenCamera

In ThreeJS, a camera is either 2D or 3D, and defines its own coordinate system through a number of transform matrices. The objects in a renderpass are drawn by ThreeJS using a camera's position and coordinate space as a reference; cameras therefore define the coordinate spaces, not the objects or drawing canvas themselves. The 1401 cameras correspond to the following spaces:

* BackgroundCamera - this uses a 2D coordinate space that is matched to the pixel dimensions of the WebGL canvas, with the camera centered in the middle of the screen (0,0). The upper-left corner is (-canvasWidth/2, -canvasHeight/2).
* WorldCamera - this can either be a 2D or 3D camera. It is initially set to point at the middle of the WorldSpace, which can use arbitrary coordinates defined during `RENDERER.Initialize({parameters})`. When adding objects to WorldSpace, you should give them coordinates that corresponded to your world space. This camera is initially set to show as much of the worldspace in one view; you can change its origin and direction to choose what to display during gameplay. 
* ScreenCamera - This is similar to BackgroundCamera in that it uses the same coordinate system, but it is locked to the screen origin at 0,0. It's intended for use drawing user interface elements using pixel dimensions, this this isn't a hard rule.

To create drawable objects, use **VisualFactory**. To manipulate cameras, you need to access the **Viewport** module. 

#### TIPS

If you type `InspectModule('renderer')` in the Javascript console, you'll see the list of methods it supports. Here's an organized and grouped list:
~~~
SYSTEM FUNCTIONS
function	Initialize ( parm )
function	Render ()
function	AutoRender ()
function	HeartBeat ( interval_ms )

function	AddWorldVisual ( visual )
function	SetWorldVisualFog ( fog )
function	AddWorldOverlayVisual ( visual )
function	AddBackgroundVisual ( visual )
function	AddUIVisual ( visual )
function	AddScreenOverlayVisual ( visual )
function	RemoveWorldVisual ( visual )
function	RemoveBackgroundVisual ( visual )
function	RemoveUIVisual ( visual )
function	RemoveScreenOverlayVisual ( visual )

function	SelectWorld2D ( index )
function	SelectWorld3D ( index )
function	Viewport ( index )
function	SetBackgroundImage ( textureName, callback, callee )
function	EnableMousePicks ()
function	SubscribeToMousePicks ( func )
~~~ 


Renderer initialization currently requires:
~~~ js
RENDERER.Initialize ({
    attachTo: '#container',  // WebGL attaches to this
    renderWidth: 1000,       // width of render context
    renderHeight: 1000,      // height of render context
    worldUnits: 1000         // world units to fit in shortest dim
});
RENDERER.AutoRender();
~~~