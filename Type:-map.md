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
Associative Maps are implicitly created when invoking a scope that doesn't execute a return statement. In that case, a map of the public properties is returned. 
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
The `+` operator acts special with numeric maps. If the first value is a numeric map, the `+` operator will create a new numeric map with the second value appended to the end of the new map. The `+=` operator will assign the supplied value to the end of the numeric map.
```
let arr = [1] + 2; // [1, 2]
arr += 3; // [1, 2, 3]
```