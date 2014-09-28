~~~ javascript
/* filename of this module */
define ([
	'game/sys/renderer'			// module dependency
], function ( 
	RENDERER					// module object to use
) {

///////////////////////////////////////////////////////////////////////////////
/**	NAME OF MODULE **********************************************************\

	What does this module due, anyway?


///////////////////////////////////////////////////////////////////////////////
/** PUBLIC API **************************************************************/

	var MGR = {};	// MGR, FACTORY, or CLASS
	MGR.name = "codepath.modulename";

///	SUBGROUP ////////////////////////////////////////////////////////////////
///	This subgroup of functions is for blah blah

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

/*/	m_Initialize ( spec )
	m_Initialize is called by MGR.Initialize etc
/*/	function m_Initialize ( myVariable ) {

		// all module function names begin with m_ and use CamelCase afterwards
		// function names are generally UpperCaseCamelCase, which is different
		// from traditional Javascript which uses lowerCaseCamelCase for
		// all functions/methods/properties except for constructor functions. 
		// see http://javascript.crockford.com/code.html

		// all passed variables into a function/method use lowerCaseCamelCase
		// all local variables use underscore_for_space variable naming
		// all public class methods use UpperCamelCase
		// all public class properties use lowerCamelCase
		// all private class methods use PRI_UpperCamelCase
		// all private class properties use _lower_underscore_separated
		// getters use PropertyName()
		// setters use SetPropertyName()
		// static class variables are attached to the constructor function
		// modules exporting classes export the exact same function name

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