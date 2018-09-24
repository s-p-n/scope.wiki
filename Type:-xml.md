## The `xml` Type
Syntax (xml-block): `<tagname (argname(=argvalue)?)*>(xml-control-code ;)*</tagname>`

Syntax (xml-short): `<tagname (argname(=argvalue)?)* />`

The XML type in Scope resembles HTML, but has the full power of Scope. Semicolons are required in xml-control-code. There are only subtle differences between xml-control-code and regular control code. Before we get in depth into the nitty-gritty details, let's explore a rundown of _what can be done_ and then get into _how it works_.
First, a simple example with nothing special:
```
let foo = <div id="foo">
	<span class="bar">
		"Hello, World";
	</span>;
</div>;
print(foo); // <div id="foo"><span class="bar">Hello, World</span></div>
```
Printing `foo` will actually print the string representation of `foo`. Don't let this fool you, `foo` is basically what the browser would call `HTMLDivElement` with 1 childNode, that is `HTMLSpanElement` with 1 child node that is `TextNode` with the value `Hello, World`.

To understand how the XML type works, you must first understand how the Scope Language Expressions themselves work, and a little bit of how web browsers work. The XML type is very simple- When it see's an expression in the xml-control-code, it tries to convert that value into some kind of node. If the value is a string (like `"Hello, World"`), it converts it into a text-node. If the value is a tag, well it does what you'd expect. _Arguments are a different story, and we'll get there shortly._ Sometimes this gets tricky when placing the XML into a browser. Browsers try to parse HTML. 

> It would be awesome if web browsers simply accept Scope, but they don't right now- but that's okay, we can work with this. There are a few special cases where xml-control-code helps to create a very powerful templating engine.

### Using Maps in `xml-control-code`
When a Map is placed as xml-control-code, the values are destructed from the map and placed as child-nodes. 
```
let list = ["foo", "bar", "baz"];
print(<span>list;</span>); // <span>foo bar baz</span>
```