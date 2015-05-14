# Overview

>"JavaScript® (often shortened to JS) is a lightweight, interpreted, object-oriented language with first-class functions, most known as the scripting language for Web pages, but used in many non-browser environments as well such as node.js or Apache CouchDB. It is a prototype-based, multi-paradigm scripting language that is dynamic, and supports object-oriented, imperative, and functional programming styles."
-Mozilla Developer Network

This guide outlines a practical introduction to understanding JavaScript and a collection of industry-tested resources to further educate yourself deeper on concepts. From this point on the Mozilla Developer Network will be referred to as "MDN".

# Basics

## Syntax by Example

You ready? No? That's okay. Context is often the best way to start, so lets jump in with an example:

```JavaScript
// White Space (including tabs) have little meaning
// beyond readability except within quotes

var myPersona = {           // literal Object creation, just key-values
    "name": "Sudo",
    "skills": [             // an Array assigned to a property of an Object
        "JavaScript",
        "hacking",
        "nomad"
    ],
    "awesomeness": 9
    },
    playTime = false,       // declaration of a Boolean primitive
    workHours;              // defaults to an "undefined" primitive

// (above) BEST-PRACTICE:
// consecutive variable declaration saves memory (fewer "var" declarations)
// and protects you from the pitfalls of "variable hoisting"

var updateWorkedHours = function (hoursWorked) { // this is included in hoisting, named function
    if (workHours == undefined) {   // try removing this if statement
        workHours = 0;
    }
    var newHours = workHours + hoursWorked; // local-scope variable

    console.log(newHours);  // type-casted to a String
};

console.log(newHours);  // throws an uncaught exception, doesn't exist in this scope

function timeToPlay (decision) { // a named function (same as above)
    playTime = decision;
    return playTime;
}

(function () {   // an anonymous function, can make for harder debugging
    updateWorkedHours(12);

    // I'm ready to play after 12 hours
    timeToPlay(true);
})();            // a more advanced technique of self-invoking a function
```

The console output of our little example above would be:

```
12
true
Uncaught ReferenceError: newHours is not defined
```

Phew. Now that you have some exposure, you can read through the [MDN Guide for Grammar][mdn-grammar] to get some depth of the keywords and topics shown in the example. For reference, the example showed the following topics: *hoisting, dynamic-typing, type literals, self-invoking functions, variable & function declaration, simple expression, and scope*. Two especially important concepts are **hoisting** ([link][hoisting]) and **dynamic-typing** ([link][dynamictype]) as they play a larger role in understanding how your code gets processed and how data flows through variables in your program.

## Data Structures & Types

As you'll see in the [reference provided by MDN][data_structures], there are a number of primitive types (Boolean, null, undefined, Number, String, and Symbol) and the all encompassing Object data type. For an in-depth take a moment to read the reference. In this section, however, we will go a bit into **Objects**.

An **Object** is the base to create all other data structures, such as: **Arrays, Dates, Maps, Sets, and Functions** *(that's right, a Function is an Object)*. Understanding *Objects* and how to effectively manipulate them will be quintissential to becoming an skilled JavaScript developer. We'll go into that further when we talk about [Inheritance and Prototypes][intermediatejs].

You've probably heard of and even used [JSON][JSON], a universal data structure derived from the JavaScript *Object*. If not, *JSON* is a JavaScript *Object* that gets used for light-weight data transmission in the form of a *key-value store* by other languages who then parse the data structure. Just in case you need a refresher, lets take a quick look at an example of my digital persona represented in JSON and then in an Object:

**JSON**
```JavaScript
var myPersona = 
{
    "name": "Sudo",
    "skills": [
        "JavaScript",
        "hacking",
        "nomad"
    ],
    "awesomeness": 9
};
```

Pretty simple yeah? Now look at an Object:

**Object**
```JavaScript
var myPersona =
{
    "name": "Sudo",
    "skills": [
        "JavaScript",
        "hacking",
        "nomad"
    ],
    "awesomeness": 9,
    "upAwesomeness" : function (levelup) {
        // do something awesome
        this.awesomeness += levelup; // "this" keyword refers to the Object within this scope
    },
    "keys" : function () {
        return Object.keys(this); // lists out the enumerated keys of the passed in Object
    }
};

console.log(myPersona.keys());      // ["name", "skills", "awesomeness", "upAwesomeness", "keys"]
myPersona.upAwesomeness(2);
console.log(myPersona.awesomeness); // 11
```

As you can see above an *Object* in JavaScript has the ability to *perform actions via calling specified and inherited functions (or methods)*, whereas adding these to JSON would break the universal format.

Now that you have the general idea, time to learn more about *Functions*.

## Functions

There are three concepts to understand about JavaScript functions:

* Functions are *Objects*
* Functions have scope
* Functions can be nested (often called a *closure*)

In this case, simply reviewing the [guide provided by MDN][mdn-functions] (or [EloquentJS][eloquentfn]) will give you the best overview. You've already seen a few examples of these concepts now it's time to dive a bit deeper.

## Operators

The last topic that merits a bit of coverage in this practical primer are the basic JavaScript operators as they are used for much of our logic. For reference, here's the [complete list on MDN][mdn-operators].

One of the common pitfals with equality operators in JavaScript is understanding what each actually does, MDN has a great [in-depth guide][mdn-equality] with comparison charts, but here's a quick summary:

* **===** - strict equality that requires types of the operands to be the same
* **==** - loose equality that includes type casting for the operands

New to the mix with ECMAScript 6 is the **Object.is**, which changes the simple mentality of its predecessors. 

> "Aside from the way it treats **NaN**, generally, the only time **Object.is**'s special behavior towards zeros is likely to be of interest is in the pursuit of certain *meta-programming schemes*, especially regarding property descriptors when it is desirable for your work to mirror some of the characteristics of **Object.defineProperty**. If your use case does not require this, it is suggested to avoid **Object.is** and use **===** instead." -Mozilla Developer Network

# Continued Learning

Now that you've gotten a quick primer, some great resources for *tutorial-style* learning of different aspects of JavaScript:

- [Eloquent JavaScript][eloquentjs] (Free-Paid)
    + A well written book that reads like a comprehensive tutorial and now you can access a free interactive e-book online. Includes several projects to get you started and serves as a great reference book with opinion on best practices.
- [CodeSchool: JavaScript Path][codeschool] (Free-Paid)
    + Great content organized in a path from zero-hero with extensions of best practices and frameworks for web work. Depending on your learning style this could work for you. I recommend having a project to apply learned aspects that you build upon as you go through this video course.

# References & Guides

- [MDN JavaScript Guide][mdn-guide] (a go-to for in-depth coverage)
- [MDN JavaScript Reference][mdn-reference] (an industry standard)
- [7 JavaScript Resources](http://mashable.com/2011/07/03/7-great-javascript-resources/) (a compilation put together by mashable)

# Tools

- [JSFiddle](http://jsfiddle.net/) (Collaborate and a playground for code segments)
- [JSLint](http://www.jslint.com/) (Clean up your code style or JSON)

# Keep Up to Date

- [MDN JavaScript News](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript)
- [DailyJS](http://dailyjs.com/)

[intermediatejs]: JavaScript-Intermediate
[eloquentjs]: http://eloquentjavascript.net/
[codeschool]: https://www.codeschool.com/paths/javascript
[dynamictype]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Data_type_conversion
[hoisting]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Variable_hoisting
[JSON]: https://developer.mozilla.org/en-US/docs/Glossary/JSON
[data_structures]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures
[mdn-reference]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference
[mdn-guide]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
[mdn-object]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object
[mdn-functions]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions
[mdn-grammar]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types
[mdn-equality]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness
[mdn-operators]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators
[eloquentfn]: http://eloquentjavascript.net/03_functions.html#h_D2Yui+mx6D
[eloquent-grammar]: http://eloquentjavascript.net/01_values.html