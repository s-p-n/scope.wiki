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
Like all types, the XML-type is first-class. That means you can use it anywhere- as a map entry, as an argument, etc. You could have a map of tags if you wanted.
```
let list = [<a href="foo.html">"Foo";</a>, <a href="bar.html">"Bar";</a>, <a href="baz.html">"Baz";</a>];
```
Then, if you place that list in a tag it will become 3 `HTMLAnchorElement` childNodes. That's a lot of typing, though. What you'd more-likely have is a map of links and maybe names for those links.
```
let links = [
	"Foo": "foo.html",
	"Bar": "bar.html",
	"Baz": "baz.html"
];
```
It's fairly trivial to convert this map of links into something for the UI using `each`.
```
let links = [
	"Foo": "foo.html",
	"Bar": "bar.html",
	"Baz": "baz.html"
];

let linkList = each(links, (address: "", name: "") {
	return 
	<li>
		<a href=address>name;</a>;
	</li>;
});
```
Now `linkList` is a numeric map of `<li>`s with `<a>`s and stuff from the `links` map. That's a bit more useful. Odds are you probably want to put that `linkList` in a `<ul>` tag. You could do that later, or you can use `each` right inside of xml-control-code..
```
// ...
let linkList = 
<ul>
	each(links, (address: "", name: "") {
		// ...
	});
</ul>;
```
That's cool and all, and there's no need for special disambiguation operators (like wrapping dynamic values in `{{dynamic value here}}`). Let's be honest here, though the dreadful semicolons pretty much negate that fact. So far we've discussed things that every other decent templating engine can already do.

### XML Attributes
Attributes, as demonstrated above with strings, can accept scope expressions for their values. In most cases, you would use strings or sometimes booleans for attribute values. In some situations, however, there are use cases where passing other types is advantageous. 

HTML supports strings as attribute values- but sometimes special strings with syntax are needed. For example, the `style` HTML attribute accepts a string that must conform to CSS syntax rules. The `pattern` attribute accepts a string that must conform to a regular expression syntax. Several event attributes like onClick, or onLoad, etc accept a string that must conform to JavaScript syntax (for the most part).

We'll explore these few but heavily used abstractions [in a short tutorial on creating a simple registration form in Scope.](https://github.com/s-p-n/scope/wiki/Tutorial:-Simple-Registration-Form) I won't go into any database storage or anything fancy like that in this tutorial. I only want to explain an important use-case for Scope, while explaining how these 3 attribute abstractions work.

