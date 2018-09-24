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
	</li>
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

#### `pattern` Attribute Abstraction
Only `<input>` tags accept a pattern attribute, but the use-case is large enough to abstract it. It's also really easy to implement. The point of abstracting this feature is largely due to the fact that we want to use the same pattern on the server and the client. 

Here's a common use-case: We want to accept a username and password. We have some criteria we'd like the user to follow. Further, when the form is submitted we want to send that data to the server and double-check the data because web-browsers are mutable, and for several other reasons we can't trust user-input.
```
let tellServer = (event: []) {
	event.preventDefault();
	let data = [
		username: event.target.username.value,
		password: event.target.password.value
	];
	socket.emit("register", data);
	return false;
};
let userPattern = /^[a-zA-Z0-9-_]{3,32}$/;
let passPattern = /^(?=.*[a-zA-Z]+)(?=.*[0-9]+)(?=.*[^a-zA-Z0-9]).{3,32}$/;
let makeUserForm = 
<form onSubmit=tellServer>
	<label for="username">
		"Usernames may have 3-32 letters, numbers, hyphens (-) and underscores (_).";
	</label>;
	<br />;
	<input id="username" name="username" placeholder="Username" pattern=userPattern minlength=3 maxLength=32 required=true />;
	<br />;
	<label for="password">
		"Passwords may have 3-32 characters- but must contain at least 1 letter, 1 number, and 1 special character.";
	</label>;
	<br />;
	<input id="password" type="password" name="password" placeholder="Password" pattern=passPattern minlength=3 maxLength=32 required=true />;
	<br />;
	<button type="submit">"Register";</button>;
</form>;
```
Above is a simple registration form. The username and password input elements are littered with attributes describing what we want to accept as valid. This is purely for usability, not security. The purpose is to validate the inputs and tell the user if the input is valid **before** they click the button. All that can be done in vanilla HTML. **What Scope adds here, is the ability to store the same pattern on the server.**

Now, if we want to make a change to our criteria, we change one single value and the server and client both stay in sync. Going further, if we use a username or password field anywhere on our site, we can use the same pattern there, too. 

You may notice that we used our first event example, `onsubmit=tellServer`. 
#### `on[event]` Attribute Abstraction
When the XML attribute parsing engine notices a scope-type value, it just puts a reference to it like you'd expect. Now, here's where it gets technical: When the XML is converted into a string- like when it gets sent to the client- _ugly magic_ happens. Any attributes with references to scopes get converted into JavaScript source code. **All parent data and lexical scoping above that reference get thrown out, and the linkage is lost.** 

> I can't stress this enough: It is not possible to refer to anything outside of that reference. If it were possible, the security implications would be disastrous! Therefore, there are two states you need to think about in Scope: The server state, and the client state. **Those states are not implicitly shared**, but **you can explicitly share state** that you want to share.

Let's go through our client-scoped event listener now.
```
let tellServer = (event: []) {
	event.preventDefault();
	let data = [
		username: event.target.username.value,
		password: event.target.password.value
	];
	socket.emit("register", data);
	return false;
};
```
This scope is executed on the client, so has some references to things only the client state has. First, notice we accept an argument named `event`. You might remember this if you've used vanilla HTML and JavaScript with DOM events. If not, that's fine, [there](https://developer.mozilla.org/en-US/docs/Web/Events) [are](https://developer.mozilla.org/en-US/docs/Web/Events/submit) **[references](https://developer.mozilla.org/en-US/docs/Web/API/Event)** [out there](https://www.google.com/search?q=DOM%20event).

* `event.preventDefault()` will prevent the form from submitting as it normally would. We do this because we're sending the data as a web-socket emission instead of an HTTP request.
* We then create a data property, that has a map of our user-data.
* We get that user data using `event.target`. That references the tag that triggered the event- which is the `<form>` tag in this case.
* The `<form>` tag's DOM representation does weird, but useful, things for us. One thing, is it converts anything with a `name` attribute into a property with that name. I know, weird. So when we say, `event.target.username`, we're actually referencing the `<input name="username"...>` tag. To get the `value` attribute, we use `.value`- which represents what the user entered into that input field.
* `socket.emit("register", data)` will send the data to our server on the "register" channel. 

If the inputs don't match our criteria, the form is not submitted, meaning the onsubmit event is never fired. In other words, tellServer is not invoked unless/until the inputs are valid and the submit button is clicked.. Unless the web-page is modified by the user.

We can't prevent web-pages from being modified after we send them- nor is that something we want to do. Instead, we'll just assume nothing about what data we get on our "register" socket channel, and rigorously check if it matches our criteria.

Some things to keep in mind:
* `data` could be nothing at all, or an incorrect type(non-map; string, number, null, etc).
* `data` could be a map type, but have different, extra, or missing parts. It might have `username`, but not password. Or it might have `username`, `password`, and more things.
* `data` could be a map with `username` and `password`, but they may have incorrect type (non-string) values.