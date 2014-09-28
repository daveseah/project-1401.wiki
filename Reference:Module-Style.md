This is the format I use for the requireJS modules in Project 1401. It deviates from the Javascript code standards I've seen in the use of `FunctionNamesLikeThis` instead of `functionNamesLikeThis`, because I am using names as memory triggers for whether or not I should be accessing them a certain way. I don't need to remember whether the language design itself reflects my intended use, as [dcrockford's suggested standards](http://javascript.crockford.com/code.html) lean toward.

The organization of the module generally flows as follows:

* dependency block
* module description
* public object (to be returned as module object)
* local classes (not shown here)
* private variables
* private functions
* return public object

NOTE: The public object use short anonymous function attachments instead of directly hooking to the private functions themselves, largely because I like the way it syntax highlights better over performance; this codebase leans more toward structural clarity than performance.

NOTE: The width is 80 columns. I have a Sublime Text snippet that generates the comment formats so I can be consistent in their use. Each subsection has two spaces after it instead of one; use three if you want greater clarity. This is my graphic design side insisting on modular clarity.

NOTE: In general, the modules return an "API Object" that can have the methods invoked. It's impossible to access the private functions, which is nice, and the power of Javascript closures still makes the internal variables accessible inside the code itself. There is a SINGLE INSTANCE that is shared with all other modules that use it as a dependency, which is just what we want most of the time. If you want multiple instances, you will have to come up with a way to invoke this. Several modules in Project 1401 do this by creating a "MakeNewObject" type of method that does just that.

~~~ javascript
/* filename of this module */
define ([
	'game/sys/renderer'			// module dependency
], function ( 
	RENDERER					// module object to use below
) {

///////////////////////////////////////////////////////////////////////////////
/**	NAME OF MODULE **********************************************************\

	What does this module do?


///////////////////////////////////////////////////////////////////////////////
/** PUBLIC API **************************************************************/

	var MGR = {};	// use MGR, FACTORY, API, whatever makes sense
	MGR.name = "codepath.modulename";

///	SUBGROUP ////////////////////////////////////////////////////////////////
///	this is a group of related functions

//	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/*/	Function Name Parameters
	What does this function do?
/*/	MGR.Initialize = function () {
		console.log(this.name,"Initialize");
		m_Initialize();
	};

//	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/*/	Function Name Parameters
	What does this function do?
/*/	MGR.LoadAssets = function () {
		console.log(this.name,"LoadAssets");
	};


///////////////////////////////////////////////////////////////////////////////
/** MODULE PRIVATE VARIABLES ************************************************/

	var m_array = [];		// all module vars begin with m_, underscore lc
	var CONSTANT = 123;		// module-wide constants are all upper-case


///////////////////////////////////////////////////////////////////////////////
/** MODULE PRIVATE FUNCTIONS ************************************************/

/// REQUIRED RUNTIME METHODS /////////////////////////////////////////////////

//	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/*/	m_Initialize ( spec )
	m_Initialize is called by MGR.Initialize etc
/*/	function m_Initialize ( myVariable ) {
		console.assert(myVariable,"required myVariable not passed");
	}


/// OTHER METHODS WHATEVER ////////////////////////////////////////////////////

//	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
/*/ Print the type of the object that is passed to console
	This is used as an example
/*/	function m_PrintObjectType ( obj ) {
		console.log("passed object type is",typeof obj);
	}


///////////////////////////////////////////////////////////////////////////////
/** RETURN MODULE DEFINITION FOR REQUIREJS ***********************************/
	return MGR;
	
});
~~~