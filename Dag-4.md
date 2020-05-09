JS Bootcamp | Bronnen - dag 4 | Romy | 4/5/2020

# Bronnen = dag 4

## Scope

### [Eloquent JavaScript - Binding and Scope (book)](https://eloquentjavascript.net/03_functions.html#h_XqQR5FlX+8)

_Read the except about binding and scope in third chapter of the Eloquent JavaScript book._

**Bindings and scopes**

const hummus = function(factor) {

const ingredient = function(amount, unit, name) {

let ingredientAmount = amount \* factor;

if (ingredientAmount \&gt; 1) {

unit += &quot;s&quot;;

}

console.log(`${ingredientAmount} ${unit} ${name}`);

};

ingredient(1, &quot;can&quot;, &quot;chickpeas&quot;);

ingredient(0.25, &quot;cup&quot;, &quot;tahini&quot;);

ingredient(0.25, &quot;cup&quot;, &quot;lemon juice&quot;);

ingredient(1, &quot;clove&quot;, &quot;garlic&quot;);

ingredient(2, &quot;tablespoon&quot;, &quot;olive oil&quot;);

ingredient(0.5, &quot;teaspoon&quot;, &quot;cumin&quot;);

};

The code inside the ingredient function can see the factor binding from the outer function. But its local bindings, such as unit or ingredientAmount, are not visible in the outer function.

### [You Don&#39;t Know JS - Block scope (book)](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch4.md)

window.something=42;

letsomething=&quot;Kyle&quot;;

console.log(something);

// Kyle

console.log(window.something);

// 42

The let declaration adds a something global variable but not a global object property. The effect then is that the something lexical identifier shadows the something global object property.

It&#39;s almost certainly a bad idea to create a divergence between the global object and the global scope. Readers of your code will almost certainly be tripped up.

A simple way to avoid this gotcha with global declarations: **always use**  **var**  **for globals.**  **Reserve**  **let**  **and**  **const**  **for block scopes.**

**ES Modules (ESM)**

Despite being declared at the top level of the ( **module** ) file, in the outermost obvious scope, studentName and hello are not global variables. Instead, they are module-wide, or if you prefer, &quot;module-global.&quot;

**Node**

Before processing, Node effectively wraps such code in a function, so that the var and function declarations are contained in that wrapping function&#39;s scope, **not** treated as global variables.

So how do you define actual global variables in Node? The only way to do so is to add properties to another of Node&#39;s automatically provided &quot;globals,&quot; which is ironically called global.

global is a reference to the real global scope object, somewhat like using window in a browser JS environment.

**JS environments**

Reviewing the JS environments we&#39;ve looked at so far, a program may or may not:

- Declare a global variable in the top-level scope with var or function declarations—or let, const, and class.
- Also add global variables declarations as properties of the global scope object if var or function are used for the declaration.
- Refer to the global scope object (for adding or retrieving global variables, as properties) with window, self, or global.

### [Scope in JavaScript - HTTP 203](https://www.youtube.com/watch?v=5LEuJNLfLN0)

**global scope**

- self
- window
- global
- globalThis

## Hoisting

### [Mozilla Developer Network - Hoisting (article)](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)

console.log(num);// Returns undefined, as only declaration was hoisted, no initialization has happened at this stage

var num;// declaration

num =6;// initialization

console.log(num);// throws ReferenceError exception

num =6;// initialization

// No hoisting, but since initialization also causes declaration (if not already declared), variables are available.

a = &#39;Cran&#39;; //Initialize a

b = &#39;berry&#39;; //Initialize b

console.log(a + &quot;&quot; + b); // &#39;Cranberry&#39;

## Closures

### [Fun Fun Function - Closures (video)](https://www.youtube.com/watch?v=CQqwU2Ixu-U)

JS functions zijn closures

Dit is te zien bij een functie in een functie. In de inner function kan een variabele gebruikt worden die in de outer function staat.

function makeFunc() {

var name = &#39;Mozilla&#39;;

function displayName()

{ alert(name);

}

return displayName;

}

var myFunc = makeFunc();

myFunc();