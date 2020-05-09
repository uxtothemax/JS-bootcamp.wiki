JS Bootcamp | Bronnen - Dag 2 | Romy | 24/4/2020

# Bronnen – dag 2

## Functions; parameters and arguments

### [The Coding Train - Function Basics (video)](https://www.youtube.com/watch?v=wRHAitGzBrg)

p5 library: bestaat uit vaste woorden voor JS, zoals function, var, if, background()

background(0) = zwarte achtergrond

als dit in een functie staat, maar de functie wordt nog aangeroepen, wordt de achtergrond alsnog zwart, omdat background() deel is van de p5 library

hiervoor heeft background wel per se een argument nodig

**modularity**

opdelen in meerdere functies om overzicht in je code te brengen

**reusability**

 arguments parameters

### [The Net Ninja - Modern JavaScript functions (video)](https://www.youtube.com/watch?v=xUI5Tsl2JpY)

**function expression**

_let hier op de puntkomma aan het einde:_

const speak = function() {

};

_calling deze function:_

speak();

function expressions worden niet gehoist, dus je kunt niet de functie callen voordat je de functie hebt geexpressed

handig om function expressions te gebruiken, want dan wordt je verplicht om eerst te callen, wat je code leesbaarder maakt

**parameters**

function (name) {

}

name = local (binnen functie) variabele aanmaken die binnen dit code block (van de function) kan wordt gebruikt

callen kan alleen als je bij het callen de parameter een value geeft

er kan ook een default value worden gebruikt in een parameter (dan hoef je ook geen value per se in te vullen bij het callen:

function (name = &#39;mario&#39;) {

}

**arrow function**

const calcArea = (radius) =\&gt; {

return 3.14 \* radius\*\*2;

};

of

const calcArea = () =\&gt; {

};

of (met één parameter kun je de haakjes weghalen + single line, dus de return kan ook weg):

const calcArea = radius =\&gt; 3.14 \* radius\*\*2;

**callback functions**

let people = [&#39;mario&#39;, &#39;luigi&#39;, &#39;bowser&#39;];

const logPerson = (person, index) =\&gt; {

console.log(&#39;${index} – hello ${person}&#39;);

};

people.forEach(logPerson);

// -\&gt; 0 – hello mario
 1 – hello luigi
 2 – hello bowser

### [Eloquent JavaScript - Functions (book)](https://eloquentjavascript.net/03_functions.html)

**Bindings and scopes**

const halve = function(n) {

return n / 2;

};

let n = 10;

console.log(halve(100));

// → 50

console.log(n);

// → 10

(verschillen tussen var, let en const: [JavaScript Let, Const &amp; Var: A Complete Guide](https://www.youtube.com/watch?v=dzEieWaOJE0))

**arrow functions (alleen ES6)**

The arrow comes _after_ the list of parameters and is followed by the function&#39;s body. It expresses something like &quot;this input ( **the parameters** ) produces this result ( **the body** )&quot;.

**call stack**

The place where the computer stores this context is the _call stack_. Every time a function is called, the current context is stored on top of this stack. When a function returns, it removes the top context from the stack and uses that context to continue execution.

**calling too little parameters**

function minus(a, b) {

if (b === undefined) return -a;

else return a - b;

}

console.log(minus(10));

// → -10

console.log(minus(10, 5));

// → 5

**closure**
= being able to reference a specific instance of a local binding in an enclosing scope

In the example, multiplier is called and creates an environment in which its factor parameter is bound to 2. The function value it returns, which is stored in twice, remembers this environment. So when that is called, it multiplies its argument by 2. (zie hieronder)

function multiplier(factor) {

return number =\&gt; number \* factor;

}

let twice = multiplier(2);

console.log(twice(5));

// → 10

**recursive functions**
= a function that calls itself

function findSolution(target) {

function find(current, history) {

if (current == target) {

return history;

} else if (current \&gt; target) {

return null;

} else {

return find(current + 5, `(${history} + 5)`) ||

find(current \* 3, `(${history} * 3)`);

}

}

return find(1, &quot;1&quot;);

}

console.log(findSolution(24));

// → (((1 \* 3) + 5) \* 3)

A useful principle is to not add cleverness unless you are absolutely sure you&#39;re going to need it. It can be tempting to write general &quot;frameworks&quot; for every bit of functionality you come across. Resist that urge. You won&#39;t get any real work done—you&#39;ll just be writing code that you never use.

**Exercises**

_Recursion_

// Your code here.

function isEven(number) {

if (number%2 == true) {

return false;

}

else if (number \&lt; 0) {

return &quot;??&quot;;

}

else {

return true;

}

}

console.log(isEven(50));

// → true

console.log(isEven(75));

// → false

console.log(isEven(-1));

// → ??

_Bean counting_

You can get the Nth character, or letter, from a string by writing &quot;string&quot;[N]. The returned value will be a string containing only one character (for example, &quot;b&quot;). The first character has position 0, which causes the last one to be found at position string.length - 1. In other words, a two-character string has length 2, and its characters have positions 0 and 1.

Write a function countBs that takes a string as its only argument and returns a number that indicates how many uppercase &quot;B&quot; characters there are in the string.

Next, write a function called countChar that behaves like countBs, except it takes a second argument that indicates the character that is to be counted (rather than counting only uppercase &quot;B&quot; characters). Rewrite countBs to make use of this new function.

// Your code here.

console.log(countBs(&quot;BBC&quot;));

// → 2

console.log(countChar(&quot;kakkerlak&quot;, &quot;k&quot;));

// → 4

hint:

Your function will need a loop that looks at every character in the string. It can run an index from zero to one below its length (\&lt; string.length). If the character at the current position is the same as the one the function is looking for, it adds 1 to a counter variable. Once the loop has finished, the counter can be returned.

Take care to make all the bindings used in the function _local_ to the function by properly declaring them with the let or const keyword.

## Higher-order functions

### [The Coding Train - Higher Order Functions (video)](https://www.youtube.com/watch?v=H4awPsyugS0)

**higher order functions**

= functies die óf een functie als argument gebruiken, óf een functie als output geven (return …)

bijv. map(), sort(), reduce(), filter()

### [Eloquent JavaScript - Higher Order (book)](https://eloquentjavascript.net/05_higher_order.html)

**filtering arrays**

filter _loopt_ door de hele array

function filter(array, test) {

let passed = [];

for (let element of array) {

if (test(element)) {

passed.push(element);

}

}

return passed;

}

console.log(filter(SCRIPTS, script =\&gt; script.living));

// → [{name: &quot;Adlam&quot;, …}, …]

**transforming with map**

function map(array, transform) {

let mapped = [];

for (let element of array) {

mapped.push(transform(element));

}

return mapped;

}

let rtlScripts = SCRIPTS.filter(s =\&gt; s.direction == &quot;rtl&quot;);

console.log(map(rtlScripts, s =\&gt; s.name));

// → [&quot;Adlam&quot;, &quot;Arabic&quot;, &quot;Imperial Aramaic&quot;, …]

**summerizing with reduce**

function reduce(array, combine, start) {

let current = start;

for (let element of array) {

current = combine(current, element);

}

return current;

}

console.log(reduce([1, 2, 3, 4], (a, b) =\&gt; a + b, 0));

// → 10

The some method tests whether any element matches a given predicate function. And findIndex finds the position of the first element that matches a predicate.

### [Higher-order functions - Part 1 of Functional Programming in JavaScript](https://www.youtube.com/watch?v=BMUiFMZr7vk&amp;list=PL0zVEGEvSaeEd9hlmCXrk5yUyqUag-n84)

**filtering arrays**

var isDog = function(animal) {
 return animal.species === &#39;dogs&#39;;
 };

var dogs = animals.filter(isDog);
 var otherAnimals = animals.reject(isDog);