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

We'll explore these few but heavily used abstractions in a short tutorial on creating a simple registration form in Scope. I won't go into any database storage or anything fancy like that in this tutorial. I only want to explain an important use-case for Scope, while explaining how these 3 attribute abstractions work.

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
	<input 
		id="username" 
		name="username" 
		placeholder="Username" 
		pattern=userPattern 
		minlength=3 
		maxLength=32 
		required=true 
	/>;
	<br />;
	<label for="password">
		"Passwords may have 3-32 characters- but must contain at least 1 letter, 1 number, and 1 special character.";
	</label>;
	<br />;
	<input 
		id="password" 
		type="password" 
		name="password" 
		placeholder="Password" 
		pattern=passPattern 
		minlength=3 
		maxLength=32 
		required=true 
	/>;
	<br />;
	<input id="email" type="email" name="email" placeholder="Email" />;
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
* We then create a `data` property that has a map of our user-data.
* We get that user data using `event.target`, which references the tag that triggered the event- which is the `<form>` tag in this case.
* The `<form>` tag's DOM representation does weird, but useful, things for us. One thing, is it converts anything with a `name` attribute into a property with that name. I know, weird. So when we say, `event.target.username`, we're actually referencing the `<input name="username"...>` tag. To get the `value` attribute, we use `.value`- which represents what the user entered into that input field.
* `socket.emit("register", data)` will send the data to our server on the "register" channel. 

If the inputs don't match our criteria, the form is not submitted, meaning the onsubmit event is never fired. In other words, tellServer is not invoked unless/until the inputs are valid and the submit button is clicked.. Unless the web-page is modified by the user.

We can't prevent web-pages from being modified after we send them- nor is that something we want to do. Instead, we'll just assume nothing about what data we get on our "register" socket channel, and rigorously check if it matches our criteria.

Some things to keep in mind when dealing with user input in general:
* User input could be nothing at all, or an incorrect type(non-map; string, number, null, etc).
* User input could be a map type, but have different, extra, or missing parts. It might have `username`, but not password. Or it might have `username`, `password`, and more things.
* User input could be a map with `username` and `password`, but they may have incorrectly typed (non-string) values.
The `serve` package has built-in web-socket support, and offers a few features to help us. When you add a socket listener on the server, `data` will always be a map. The `serve` library attempts to convert the data into a map- expecting JSON. If it fails for any reason, then a map containing 2 properties (error, and input) is returned.

On the event of an error, you get a map like this:
```
[
	error: (string),
	input: (string)
]
```
If there is no error, you can be certain that the data is a map type- but that's where certainty ends. So, to start building our socket listener for our server, we use the `server.on` api method.
```
server.on("register", (client: [], data: []) {
	if (data.has("error"), {
		print(data.error);
		client.emit("register", "Something went wrong..");
	}, {
		// code to handle data here
	});
});
```
`client` in this case is the serve web-socket client. It has an `emit` method, and a `broadcast` method. Both are wrappers of Socket.IO's respective client methods.

`data`, as stated above, is a map- either an error or parsed JSON from the client.

We check if data has the 'error' property, and if it does, then we print the error message and use `client.emit("register")` to tell the client "Something went wrong.."

:1st_place_medal: There is a cool way we're going to deal with handling messages sent to the client.
Before we get into that, let's validate our user data:
```
// ... assuming data doesn't have an error:
let cond = data.has("username");
cond = cond and userPattern.test(data.username);
cond = cond and data.has("password");
cond = cond and passPattern.test(data.password);
```
Okay, so we have to check that username exists, and that it matches our pattern from before, and the same with password. We combine booleans using `and` here. If anything is false, then `cond` remains false.

Now, based on what `cond` is (true or false), we tell the user one of two things: The input is good, or the input is bad. If the input is bad, we can tell the user why. If it's good, let's just tell the user it's good. 


#### `style` Attribute Abstraction
Let's go a step further though, in style! Scope abstracts the `style` attribute. It accepts an Associative Map in the shape of CSS. One fun note, is that Scope properties are allowed to have dashes `-` without quotes. That small language feature makes writing CSS as associative maps quite self-explanatory:
```
[
	color: "green",
	font-weight: "bold"
]
```
The conditional function `if` accepts 3 arguments. 
* The first (condition) is a boolean value (true or false).
* The second (truthyScope) is a scope to execute if the condition is true.
* The third (falsyScope) is a scope to execute if the condition is false.
The if() function will invoke and return the result from either the truthyScope or falsyScope.
If no scope is given in either case, it returns an empty map (simulating an empty scope invocation).

With that said, we can assign the if function to a property, and safely assume it has 1 of two values.
```
let text = if (cond, {
	return 
	<span style=[
		color: "green",
		font-weight: "bold"]>
		"Registration passes criteria.";
	</span>;
}, {
	return 
	<span style=[
		color: "red", 
		font-weight: "bold"]>
		"Registration doesn't pass criteria. Username and Password must be at least 3 characters long.";
	</span>;
});
```
Now, we have a property named `text` that has one of two possible `<span>` nodes representing the validity of the user's input. We can send that node directly to the client using `client.emit`.
```
client.emit("register", text);
```

So, altogether, our server's "register" listener looks like this:
```
server.on("register", (client: [], data: []) {
	if (data.has("error"), {
		print(data.error);
		client.emit("register", "Something went wrong..");
	}, {
		let cond = data.has("username");
		cond = cond and userPattern.test(data.username);
		cond = cond and data.has("password");
		cond = cond and passPattern.test(data.password);
		let text = if (cond, {
			return 
			<span style=[
				color: "green",
				font-weight: "bold"]>
				"Registration passes criteria.";
			</span>;
		}, {
			return 
			<span style=[
				color: "red", 
				font-weight: "bold"]>
				"Registration doesn't pass criteria. Username and Password must be at least 3 characters long.";
			</span>;
		});
		client.emit("register", text);
	});
});
```

Our example is almost finished. All we need now is something on the client to accept a "register" emission. That's where our server's response goes after the register form is submitted. 

#### `bind-(in|out)` Attribute Addition

The `serve` package to the rescue again. On the client, `serve` provides some API methods like `socket`, `jQuery`, and more. So we have some possibilities there. We could simply put a script with a socket listener, and work with the data manually. But fortunately for us, we're sending an XML-type. `serve` has 2 special attributes, `bind-in` and `bind-out`.
* `bind-in` is for user-input. It asks for 2 things- an event to listen for, and channel to send on. `<input bind-in="keyup:foo" />` will send the value of the input to the channel `foo` everytime a key on the user's keyboard is released.
* `bind-out` is for server output. It asks for the name of a channel to listen on. Everytime the client receives data on that channel, it sets the inner-html to that value.

We're interested in `bind-out` in this example. We'll use it with a div. Here's the entire document we're going to send to our clients:
```
let page = 
<html>
<head>
	<title>"register";</title>;
</head>;
<body>
	<div bind-out="register" />;
	makeUserForm;
</body>;
</html>;
```
Now we have a `page` property we can send to the client.. but how? `serve` has a wrapper for the express API's `get` method.
* `server.get()` accepts 2 arguments.
* The first argument is a string representing the request to listen for.
* The second argument is a scope that gets invoked with a `client` argument when the request is received.

The `client` argument is a map with `request` and `response` from express. `response` is given a special `render` method- different from express' default render method. In express `render` is made specifically for templating engines. In scope, we just use the XML type as our templating engine, and it's already set up and ready to use in `serve` with the _ugly magic_ explained herein this tutorial.

Here's how to listen on "/" and send it our `page` property:
```
server.get("/", (client: []) {
	client.response.render(page);
});
```

By default, `serve` doesn't listen on any ports. `serve` also doesn't implicitly send all the JavaScript needed for our site to work by default. If we want the events, web-sockets, jQuery, and other features to work on the client, we have to set a flag named `clientScope` to true. So, this is how to set up the server listener:
```
server.listen([port: 8000, clientScope: true]);
```

The full example of our server example looks like this:
```
let server = import "serve"();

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
	<input 
		id="username" 
		name="username" 
		placeholder="Username" 
		pattern=userPattern 
		minlength=3 
		maxLength=32 
		required=true 
	/>;
	<br />;
	<label for="password">
		"Passwords may have 3-32 characters- but must contain at least 1 letter, 1 number, and 1 special character.";
	</label>;
	<br />;
	<input 
		id="password" 
		type="password" 
		name="password" 
		placeholder="Password" 
		pattern=passPattern 
		minlength=3 
		maxLength=32 
		required=true 
	/>;
	<br />;
	<input id="email" type="email" name="email" placeholder="Email" />;
	<button type="submit">"Register";</button>;
</form>;

let page = <html>
<head>
	<title>"register";</title>;
</head>;
<body>
	<div bind-out="register" />;
	makeUserForm;
</body>;
</html>;

server.on("register", (client: [], data: []) {
	if (data.has("error"), {
		print(data.error);
		client.emit("register", "Something went wrong..");
	}, {
		let cond = data.has("username");
		cond = cond and userPattern.test(data.username);
		cond = cond and data.has("password");
		cond = cond and passPattern.test(data.password);
		let text = if (cond, {
			return 
			<span style=[
				color: "green",
				font-weight: "bold"]>
				"Registration passes criteria.";
			</span>;
		}, {
			return 
			<span style=[
				color: "red", 
				font-weight: "bold"]>
				"Registration doesn't pass criteria. Username and Password must be at least 3 characters long.";
			</span>;
		});
		client.emit("register", text);
	});
});

server.get("/", (client: []) {
	client.response.render(page);
});

server.listen([port: 8000, clientScope: true]);
```