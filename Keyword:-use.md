## The `use` Statement
Syntax: `use <expression:scope> [only ( <string> [, <string>]* ) ]?`

When thinking DRY (Don't Repeat Yourself), it's often useful to extend the functionality of other [scopes](https://github.com/s-p-n/scope/wiki/Type:-scope). The purpose of `use` is to fulfill that need. Unlike `extend` from other languages, `use` offers the `only` option- which lets us explicitly define what parts of a scope we would like to use. 

When a `scope` is used with the use keyword, the public and protected [properties](https://github.com/s-p-n/scope/wiki/Properties-(Variables)) are injected into the context that used it.
```
let usee = {
	protected foo = "Hello from usee";
	public baz = "I'm baz";
};

let user1 = {
	use usee;
	return foo;
};

let user2 = {
	use usee only ("foo");
	public bar = foo;
};
user1(); // "Hello from usee"
user2();
/*
[ bar: "Hello from usee" ]
note: foo is a protected property, so is not released into the map.
If foo were public, both foo and bar would be in the resulting map.
*/
```
## Placement
Typically, `use` statements are at the top of the scope declaration or file, however there are no syntax rules or limitations enforcing where the `use` statement must be. It's perfectly legal to have several `use` statements in a single scope.