[modstyle]:/daveseah/project-1401/wiki/Reference:Module-Style

Because Javascript provides no compile-time type checking (and I am purposefully avoiding Typescript so I learn Javascript's nuances) I've evolved a set of coding conventions to help me remember what is what. I like to see the concepts reflected in code structure too. My code conventions are not standard Javascript, and maybe are influenced a bit by C#

I also think functions and variables should be grouped by purpose, not listed alphabetically, particularly in a learning context. This helps illuminate the concepts behind the architecture, and provides a place where one can insert helpful comment block that reminds us how it's used. This is better explained on the [Reference:Module Style][modstyle] page.

I like to avoid nested code blocks as much as possible, because who likes counting brackets? I use structures that return early, and I avoid defining functions inside of object literals because they look horrible.

## Code Contexts

The RequireJS module format (also known as Asynchronous Model Definition or [AMD](http://requirejs.org/docs/whyamd.html)) has just the requirement of returning some kind of object. However, with Javascript's prototypal inheritance, closures, lack of block scope, and the context-based mystery of what `this` means, making a module that makes SENSE wasn't very obvious to me at first.

I found there are three main contexts for establishing my coding conventions, which are based on the experience of writing modular Javascript and getting used to the way it handles object inheritance, variable scope, and closures.

The main code contexts are **api**, **module** and **class**. You can see these referenced in the [module style][modstyle] page.

### API Code Context Conventions

For most of my top-level game system modules, I'm returning an object with functions attached to it. This is what I refer to as the "API" object, and the pattern looks like this:
~~~ javascript
var API = {};
API.propertyLikeThis = 123;
API.FunctionLikeThis = function ( myVariable ) {
};
return API;
~~~
The rules:

* Exported functions use `NamesLikeThis`
* Exported function names use anonymous functions so the parameters are visible in the API declaration.
* Do any run-time type checking here too, so reading the function will give hints to its proper use, as opposed to burying it elsewhere.
* Passed variable names are `variablesLikeThis`. Internal variables are `variables_like_this`. This is a general convention.

### Module Code Conventions

After the API section, you can create variables and functions. Since the entirety of the module is wrapped in an anonymous function (see the define block at the very top), that means every variable and function created is scoped inside it. You don't have to worry about polluting global space (aka the `window` object in the DOM).

Furthermore, if you call any functions from the API object functions, through the magic of Javascript closures you can access all these functions and variables. Keep in mind, though, that there's a single instance of all these functions and values. I tend to use the modules as factories, so the private code is all black box factory stuff that manages itself.

Here's a condensed example that creates objects using private module functions and variables, returning them to the caller of the module through `MakeObject()`;
~~~javascript
// export module object (see API code conventions section)
var API = {};

// private module vars
var m_collection = {};
var m_array = [];
var m_object_counter = 0;
var MODE_INIT = 0;
var MODE_RUN = 1;

// private module functions
function API_MakeObject ( nameOfObject ) {
    var name_obj = nameOfObject || 'default name';
    var obj = m_NewObject ( name_obj );
    return obj;
}
function m_NewObject ( nameOfObj ) {
    if (m_collection[nameOfObj]) {
        console.error(nameOfObj,'already exists');
        return;
    }
    var new_obj = {
        name: nameOfObj,
        id: m_object_counter++,
        mode: MODE_INIT
    };
    m_array.push(new_obj);
    m_collection[nameOfObj]=new_obj;
    return new_obj;
}

// export module (see API code conventions section)
   API.MakeObject = function ( stringName ) {
       if (typeof stringName!==='string') {
           console.log("must pass string as first parameter");
           return;
       }
       return API_MakeObject ( stringName );
   };

   return API;
   // end of module
~~~
The rules: 

* all module-wide private variables are like `m_variable_name`
* designate functions intended for use by exported module as `API_FunctionName`
* all other function names are like `m_FunctionName`
* all module-wide private variables are like `m_variable_name` (this is a general rule)
* all passed parameters into functions use camelCase like `nameOfObject` (this is a general rule)

### Class Code Conventions

		// within a class:
		// designate private with PRI_FunctionName
		// all public class methods use UpperCamelCase
		// all public class properties use lowerCamelCase
		// all private class methods use PRI_UpperCamelCase
		// all private class properties use _lower_underscore_separated
		// getters use PropertyName()
		// setters use SetPropertyName()
		// static class variables are attached to the constructor function
		// for better privacy, use a private object


