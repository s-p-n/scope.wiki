## The `map` Type
Syntax (numeric): `[ <expression> (, <expression>)* ]`

Syntax (associative): `[ (<id>|<string>) : <expression> (, ...)* ]`

Maps are numeric or associative lists of data that retain their order. Maps can be created using the square brackets `[` and `]`. 
```
let numericMap = [1, 2 ,3];
let associativeMap = [
	a: 1,
	b: 2,
	c: 3
];
```
Associative Maps are implicitly created when invoking a [scope](https://github.com/s-p-n/scope/wiki/Type:-scope) that doesn't execute a return statement. In that case, a map of the public [properties](https://github.com/s-p-n/scope/wiki/Properties-(Variables)) is returned. 
```
let someScope = {
    public a = 1;
    public b = 2;
    public c = 3;
    protected d = 4;
    private e = 5;
};
print(someScope()); // [a: 1, b: 2, c: 3]
```
The Scope Runtime uses maps _under the hood_ to store [properties](https://github.com/s-p-n/scope/wiki/Properties-(Variables)). Separate maps are created for `let`, `public`, `protected`, and `private` for each scope. With that brings up something special with the [use statement](https://github.com/s-p-n/scope/wiki/Keyword:-use). It's possible to use the `return` statement with a map containing members named `public` and `protected` for use with the `use` statement. However, a [scope](https://github.com/s-p-n/scope/wiki/Type:-scope) invoked normally would return the map directly.
```
let foo = {
	let result = ["public": [a: 1, b: 2, c: 3]];
	return result;
};
let bar = {
	use foo;
};
print(foo()); // [public: [a: 1, b: 2, c: 3]]
print(bar()); // [a: 1, b: 2, c: 3]
```
It should be noted that because `public` and `protected` are keywords in Scope, you must use strings when naming or referencing properties `public` or `protected`.
### Referencing Members
You can use dot notation (`<expr:map>.<id>`) or square bracket notation `<expr:map>[<expr>]` to reference members of maps.
```
let associativeMap = [
	a: 1,
	b: 2,
	c: 3
];
let foo = "c";
print(associativeMap["a"]); // 1
print(associativeMap.b); // 2
print(associativeMap[foo]); // 3
```

### Adding to Associative Maps
You can add or change members of associative maps using the `=` assignment operator.
```
let associativeMap = [
	a: 1,
	b: 2,
	c: 3
];
associativeMap.d = 4; // [a: 1, b: 2, c: 3, d: 4]
```
### Adding values to Numeric Maps
The `+` operator acts special with numeric maps. If the first value is a numeric map, the `+` operator will create a new numeric map with the second value appended to the end of the new map. The `+=` operator will assign the supplied value to the end of the numeric map. `a += 1` is the same as `a = a + 1`.
```
let arr = [1] + 2; // [1, 2]
arr += 3; // [1, 2, 3]

let newArr = arr + 4;

print(arr); // [1, 2, 3]
print(newArr); // [1, 2, 3, 4]
```
### Gotcha with the `+` Operator and Maps.
Adding 2 maps will result, perhaps expectedly, in a multidimensional map.
```
print([1] + [2]); // [1, [2]]
```
To add _the values of_ one map onto the end of another, use `each`.
```
let arr1 = [1, 2, 3];

let arr2 = [4, 5];

each(arr2, (val: 0) {arr1 += val});

print(arr1); // [1, 2, 3, 4, 5]
```