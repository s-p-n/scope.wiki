#### Learning Coverage: Learn Scope basics by comparing Scope with JavaScript
#### Expected Audience: JavaScript coder coming to Scope

Scope and JavaScript have a lot in common. The syntax is so similar in some cases, it may be hard to tell the difference between the two languages at first glance. Most native APIs from JavaScript work in Scope out of the box. JavaScript is far more complex than Scope. In this tutorial we'll go over some differences and similarities between JavaScript and Scope.

## Scoping and Context
JavaScript Scoping works lexically. When a function is created, a child Scope is created. Each child scope has access to every member of every parent scope up to and including the global scope. There is no way to access members of child scopes.
```
var foo = "global";

function first () {
  var bar = "first";
  
  function second () {
    var baz = "second";
    console.log(foo, bar, baz); // global first second
  }
  
  second();
  console.log(foo, bar, baz); // global first undefined
}

first();
console.log(foo, bar, baz); // global undefined undefined
```
JavaScript also has block-scope, which is a little different. In older versions of JavaScript, `let` and `const` didn't exist, and all we had was `var`. In JavaScript, if you use `for`, `while`, `do`, `if`, `with`, or `else` with a block of code surrounded by `{..}` then a block-scope is created. `let` and `const` respect block-scope, but `var` does not.  To learn more about JavaScript scoping rules, [this article](https://scotch.io/tutorials/understanding-scope-in-javascript) explains it quite well.

JavaScript handles context with a `this` keyword, usually referring to an object. There's also a `new` keyword, a `class` structure and a prototype interface. Lexical scoping is far easier to understand than context. Context is basically an object. 

Fun fact: Every reference in JavaScript can look up child references, as if it is an object, whether the type is object or not. 
> Sometimes literals don't syntactically work. For example a Number literal can have decimals, so saying `0.toFixed(1)` is not okay, but `0["toFixed"](1)` works, and `0.5.toFixed(1)` also works- because only 1 decimal point can be used in a number.
```
console.log(0.5.toFixed(2)); // "0.50"
console.log(0["toFixed"](2)); // "0.00"
//console.log(0.toFixed(2)); // Uncaught SyntaxError: Invalid or unexpected token
console.log("I'm bar".replace("ar", "oring")); // "I'm boring"
```
The `toFixed` and `replace` functions are examples of built-in functions that work by taking advantage of context. We can demonstrate this by breaking one:
```
let n = 0.5;
console.log(n.toFixed.bind(0)(2))
```
Let's say `o` is an object `{getMe: function () {return this;}}`
The context of o.getMe is o. That means in the function getMe, `this` will point to o. Now, if we use `Object.create(o)` to create o2 and o3, they all 3 will have different contexts, but share the same `getMe` function.
```
var o = {
    getMe: function () {
        return this;
    }
};
var o2 = Object.create(o);
var o3 = Object.create(o);

console.log(o.getMe() === o2.getMe()); // false
console.log(o2.getMe() === o3.getMe()); // false
console.log(o.getMe() === o); // true
```
In JavaScript you can change the context of a function. One way is to use the bind Function method. `bind` works by assigning `this` a specific value instead of getting `this` from the relative context.
```
console.log(o2.getMe.bind(o3)() === o3); // true
```
In the above code, `o2.getMe.bind(o3)` returns the function `o2.getMe`- but in the context of o3. Since getMe() returns `this`, and `this` points to `o3`, `o3` is equal to the result.

Let's see the same concept, but applied to Numbers:
```
var a = 1;
var b = 1.5;
console.log(a.toFixed(2));
```