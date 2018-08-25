## The `import` Statement
Syntax: `import <string:filename>`

When a program grows in size, there comes a point where it should be divided into separate files. The `import` statement provides a way to include functionality from other files.

The `import` statement will invoke the root [scope](https://github.com/s-p-n/scope/wiki/Type:-scope) of the file, and return the result. It's useful to assign an `import` statement to a [property](https://github.com/s-p-n/scope/wiki/Properties-(Variables)), or to [use](https://github.com/s-p-n/scope/wiki/Keyword:-use) the result.

_foo.sc_:
```
public name = "Mr. Foo, to you";
```
_bar.sc_:
```
return {
    public name = "Mr. bar";
};
```
_main.sc_:
```
use import "bar.sc";
let foo = import "foo.sc";

print(foo.name, name); // Mr. Foo, to you Mr. Bar
```