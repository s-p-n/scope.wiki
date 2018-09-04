## The `scope` type
Syntax: `<arguments>? { <controlCode> }`

A `scope` is a first-class value that may be invoked later with optional arguments. `scope`s are declared using the curly braces `{` and `}`, and are optionally preceded with arguments surrounded by parens `(` and `)`. 
```
let foo = {
    print("Hello, mister");
};
foo(); // Hello, mister

let bar = (name: "") {
    print("Hello,", name);
};
bar("Joe"); // Hello, Joe
```

## Arguments
Syntax: `( <name> : <value> [, <name> : <value>]* )`

Arguments are an associative list. **Arguments must have a default value**.

_Bad_:
```
let foo = (name) {
---------------^ Syntax Error: Unexpected ')' expecting ':'
    print(name);
}
```
_Good_:
```
let foo = (name: "") {
    print(name);
}
```
Multiple arguments may be supplied by separating them with commas. When a scope is invoked, the arguments are treated as if they were [properties](https://github.com/s-p-n/scope/wiki/Properties-(Variables)) declared using `let` at the very top of the scope.

## `return` and Friends
Syntax: `return <expression>`

When a `scope` is invoked, all of the code is executed until either a `return` statement or the end of the scope. In the case of a `return` statement, the value associated is returned. Otherwise, a Map of public properties is returned. When a `scope` is used with the [use keyword](https://github.com/s-p-n/scope/wiki/Keyword:-use), the public and protected properties are injected into the context that used it.

If there is no return statement, and no public properties, an empty map is returned.

## The root
A Scope file begins with an implicit root scope. The root scope follows the same rules as any other scope, except it does not have arguments. When imported by another file, the root scope is invoked and the resulting value is returned by the import.
