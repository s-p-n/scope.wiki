## Coming from other languages?
Variables, properties, methods- or whatever you'd prefer to call them- _are essentially the same_ in Scope. There is no technical difference whether a variable is declared with `let` or `private`. Likewise, as `scopes` are truely first-class values, there is no difference between a `method` or a `function`. The purpose of a variable, property, or method is to _give a name to some value_. From here on out, **we'll try to refer to that name as a property.**

## How Are Properties Scoped?
Properties are members of the scope they are declared in. It should be noted that there is an implicit root scope. There is only one type of [scope](https://github.com/s-p-n/scope/wiki/Type:-scope) (no block-scope, etc). When a scope is invoked, (or when a file is imported), if there is no return statement, a map of public properties is returned. When a scope is used with [the use keyword](https://github.com/s-p-n/scope/wiki/Keyword:-use), the public and protected properties are injected into the context that used it.

### Important note regarding `use` and `import`:
When a scope is imported, it is invoked. Likewise, when a scope is used, it is invoked. It's great fun to use and import at the same time. But if you're going to do that, here's what will happen:
1. The `import` will load the file and invoke it, returning something (a **public** map or the returned value).
2. The `use` will then try to invoke that returned value, and attempt to build a map of public and protected properties to inject into the context.

So if you plan on creating a file that will be imported and used (extended) by another scope, you have to explicitly return a scope from the root.

_foo.sc_:
```
return {
    public foo = "hi, I'm public";
    protected bar = "hi, I'm protected";
};
```
Then, you can import and use it.

_main.sc_:
```
let baz = {
    use import "foo.sc";
    print(foo); //hi, I'm public
    print(bar); //hi, I'm protected
};
```
### Gotcha with conditional declarations:
It is not possible to use an if/else function to declare a property, because if/else introduce their own scopes and so the properties declared are scoped to those. You would, instead, declare the property first, and then use the if/else to change the value later- just as you would with `let` in JavaScript.

## `let` and `private`
When you declare a property using `let` or `private`, they are not released when their context is invoked. `let` and `private` are synonyms. The reason for the two names is purely for readability. Typically, `private` is used when practicing the Object Oriented Programming paradigm, and `let` is used in all other cases.

## `protected`
When you declare a property using `protected`, it can be injected into another scope when the context is invoked using the `use` keyword. When `use`d, the property remains protected. If the context which used the property is then invoked later, the protected property is not released. If the context which used the property is `use`d later, the protected property is released.

## `public`
When you declare a property using `public`, it is released when the context is invoked.