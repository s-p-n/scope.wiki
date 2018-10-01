#### Learning Coverage: Learn Scope basics by comparing Scope with JavaScript
#### Expected Audience: JavaScript coder coming to Scope

Scope and JavaScript have a lot in common. The syntax is so similar in some cases, it may be hard to tell the difference between the two languages at first glance. Most native APIs from JavaScript work in Scope out of the box. JavaScript is far more complex than Scope. In this tutorial we'll go over some differences and similarities between JavaScript and Scope.

# Numbers, Strings, Booleans, and Regular Expressions
In Scope you can use `print` instead of `console.log`, but you don't have to. The below code works in Scope and JavaScript.
```
// JavaScript or Scope Code in script.sc:
let foo = 1;
console.log(foo.toFixed(2)); // 1.00

/* 23.5 */
console.log(1 + 7 * 7 / 2 - 2); 

let bar = "I'm Bar.";
console.log(bar.substr(4)); // Bar.

let baz = true;
console.log(baz.valueOf()); // true

let qux = /^[\w\s]+$/m;
console.log(qux.test(bar), qux.test("im bar")); // false true

let far = bar + "\n" + "im mr bar";
console.log(far.match(qux)[0]); //  'im mr bar'
```
Executing `node script.sc` will execute the code as JavaScript and spit out:
```
1.00
23.5
Bar.
true
false true
im mr bar
```
Executing `scope script.sc` will compile the Scope code and spit out `script.js`. Executing `./script.js` or `node script.js` will spit out the same as above.

There are a few features that work in Scope but not JavaScript. Strings in Scope support multiple lines.
```
// script.sc
let foo = "
Dear Santa,
    This year for Christmas I would like a Corvette.
                                    Thanks,
                                    - A Scoper
";
print(foo);
```
Results in:
```
$ scope script.sc
Compiled to './script.js'
$ ./script.js

Dear Santa,
    This year for Christmas I would like a Corvette.
                                    Thanks,
                                    - A Scoper

```

Trying to run the code as JavaScript will give a syntax error. To modify the above code so that it works in JavaScript, we could add slashes to hide the new line, and '\n'.

The code below won't work the same in Scope. 
```
let foo = "\n\
Dear Santa,\n\
    This year for Christmas I would like a Corvette.\n\
                                    Thanks,\n\
                                    - A Scoper\n\
";
console.log(foo);
```
JavaScript now supports [template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) that support multiple lines and inline expressions.
> Template literals are string literals allowing embedded expressions. You can use multi-line strings and string interpolation features with them. They were called "template strings" in prior editions of the ES2015 specification. - MDN Web Docs

Scope supports string interpolation, too. 
```
// Scope or JavaScript Code:
let item = "Corvette";
let to = "Santa";
let from = "A Scoper";
let letter = `
Dear ${to},
    This year for Christmas I would like a ${item}.
                                    Thanks,
                                    - ${from}
`;
console.log(letter);
```
The result of the above is:
```

Dear Santa,
    This year for Christmas I would like a Corvette.
                                    Thanks,
                                    - A Scoper

```
Scope's interpolated strings look identical to JavaScript. Multi-line is fine, nesting multi-line expressions is allowed, and putting interpolated strings inside of those expressions and nesting very deeply will work. One feature JavaScript's Template Literal has that Scope's Interpolated String doesn't, is tag support.

At this time, Scope does not support ["tagged templates."](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Tagged_templates) That's why we don't call them _template literals._ If a need arises in the future, they may be implemented.

## Declarations: `var`, `let`, etc.
Scope does not support block-scope, and does not support `var`. Read below for Scoping and Context comparisons.

In Scope, `let` is pretty much the same as `let` in JavaScript. 

## JavaScript: Scoping and Context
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
var n = 0.5;
console.log(n.toFixed.bind(0)(2)); // 0.00
```
The above may be confusing even for a JavaScript Developer. In short, by binding toFixed to `0`, we're essentially calling `0["toFixed"](2)`. I'll get more into it in the next example.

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
In the above code, `o2.getMe.bind(o3)` returns the function `o2.getMe`- but in the context of o3. Since getMe() returns `this`, and `this` _binds_ to `o3`, `o3` is equal to the result.

Let's see the same concept, but applied to Numbers and Strings:
```
var a = 1;
var b = 1.5;
var c = "foo";
var d = "bar";
console.log(a.toFixed(2), b.toFixed(2)); // 1.00 1.50
console.log(c.substr(0,2), d.substr(0,2)); // fo ba
console.log(a.toFixed.bind(b)(2)); // 1.50
console.log(c.substr.bind(d)(0, 2)); // ba
```
In the above example `a.toFixed.bind(b)` will return the function `toFixed`, but in the context of `b`. So instead of returning the result for `a.toFixed(2)`, it returns the result for `b.toFixed(2)`. The same is true, respectively, with `c.substr.bind(d)`.

While JavaScript has a fairly complex suite of scoping and context features, Scope is simpler and easier to understand.

## Scope: Scoping and Context
Scope isn't truly lexically scoped. It does, however, appear to follow JavaScript's lexical scoping rules.
```
let foo = "global";
let first = {
    let bar = "first";
    let second = {
        let baz = "second";
        print(foo, bar, baz); // global first second
    };
    second();
    print(foo, bar, baz); // global first undefined
};

first();
print(foo, bar, baz); // global undefined undefined
```
Scope does not have a `this` keyword. There is a `root` scope, similar to JavaScript's `global` scope. There is no way to get a reference to the `root` scope without modifying the language (an extension or package can do this). 

Context in Scope is a bit different from JavaScript. There is no `new` keyword. Context consists of `let`, `private`, `protected`, and `public` maps. When a scope is invoked and doesn't have a return statement, it returns the `public` context.
```
let Foo = {
	public bar = "a";
	public baz = "b";
};
let foo = Foo();
print(foo.bar, foo.baz); // a b
```
When a scope is used, the `public` and `protected` maps are transferred over. In Scope, `use` is similar to JavaScript's `extends`.
```
let Foo = {
	public a = "a";
	protected b = "b";
};
let Bar = {
	use Foo;
	public getB = {
		return b;
	};
};
let bar = Bar();
print(bar.a, bar.b, bar.getB()); // a undefined b
```
From the above snippet, you can see that when Bar uses Foo, the public and protected properties from Foo are injected into the context of Bar. When Bar is invoked, it returns the public properties- this includes all the public properties from Foo and Bar. `b` is protected, so is available in the context of Bar, but is still protected. We can access `b` from inside Bar, and return it using getB(), or even assign it to a public property.

This would also work:
```
let Foo = {
	public a = "apple";
	protected b = "banana";
};
let Bar = {
	use Foo;
	public b = b;
};
let bar = Bar();
print(bar.a, bar.b); // apple banana
```

You can hack Scope context bindings a little, and control what `use` does, but not to the extent that's possible in JavaScript.
```
let map1 = [
	a: "apple"
];
let map2 = [
	b: "banana"
];
let Foo = {
	return [
		"public": map1,
		"protected": map2
	];
};
let Bar = {
	use Foo;
	public b = b;
};
let bar = Bar();
map1.a = "antelope"; // does not affect bar- but does affect future instances of Bar.
let baz = Bar();
print(bar.a, bar.b); // apple banana
print(baz.a, baz.b); // antelope banana
```
