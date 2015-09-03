The legendary class system in Ext JS (even more so in Sencha Touch) is one of the most advanced out there. React's counterpart is much simpler with way fewer options.

The fundamental difference is in the very environment these two frameworks run in. While Ext JS's mission is wide browser support, and Sencha Touch tries to stay compatible with Ext JS even though it has the luxury of a complete surrender to ECMAScript 5. 

React takes it further. Given that a compilation (transpilation) step is necessary (at least for production purposes) when using JSX, developers can enjoy the freedom to harness the beauty of ES.next. This is exactly where the initial 'shortcomings' turn into a huge advantage with React. 

## Hello World
Let's investigate a _hello world_ example with `Ext.define`:

```javascript
Ext.define('Hello', {
	extend: 'Ext.Component',
	html: 'Hello there!'
});
```
Nothing much here. It's a simple component showing html text _Hello there!_. Ext JS will automatically create HTML elements and inject that HTML in the appropriate place. 

The same thing React looks like this:

```javascript
var Hello = React.createClass({
	render: function() {
		return (
			<div>Hello there!</div>
		);
	}
});
```
`React.createClass` is pretty self-explanatory, isn't it. The only difference is you reference it with a variable instead of automatic namespace creation in Ext JS. 

There's no magical DOM insertion in React. You get to control the whole thing. Note a few things here:

1. `render` function is a must. You cannot create a React class without one. It describes the output of that component's execution. 
2. There are no quotes whatsoever. Not even around the HTML tags. That's JSX right there! 
3. The JSX part is surrounded with parenthesis. This one-liner didn't really need them, but it's a good practice to always use parenthesis. Similar to curly braces, you certainly always use them even when they're not necessary. 

***
>In real life we would probably name our Ext component under a namespace. Such as `'MyApp.Hello'`. Since we'll be using [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) there is little value in namespacing React components. 
***

The above was an example of using React in an ES5 environment. We're gonna face the future from now on and use ES.next from now on. This is what the same example would look like:

```javascript
import React from 'react';

class Hello extends React.Component {
	render() {
		return (
			<div>Hello there!</div>
		);
	}
}
```

In a modern world we _install_ react with `npm`. Then we just need to import it in every script that needs to use React. Our transpiler will know exactly where to pull it from if it's described in your `package.json`.

`import` is to ES6 what `requires` is to Ext JS. But more powerful. In example above we not just imported `react` library, we also assigned it namespace - `React`. Imagine the scenario where you'd write `import Ext from 'extjs6';`. Or call it `import MyExt from 'extjs6';` and then use `MyExt.Component` instead of `Ext.Component`. In theory, you would be able to run multiple versions of the framework side by side. 

Aside from the `import` step, the only major difference is `class` initialization. In ES6 style we define `Hello` and extend `React.Component`. If Ext JS used ES6, we'd be writing something like 

```
class Hello extends Ext.Component
```

That rings a bell doesn't it?

But hold on, I want to share a little convenience secret with you before we move on.

```javascript
import React, { Component } from 'react';

class Hello extends Component {
	render() {
		return (
			<div>Hello there!</div>
		);
	}
}
```

See what I did there? I extracted `Component` straight from `React.Component` and used it in `class` declaration. This syntactic sugar is called [**destructuring**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) and is something I suggest you get friendly with.

****
> **ES6 Classes vs `React.createClass`**
> 
> Most of the examples in this guide will use the ES6 class system. There are a few differences comparing to the conventional `createClass` method, namely regarding the configuration of *properties*, *state*, and *context*. Differences are strictly syntactical. 
>
> ES6 classes do not come with *autobinding*, which is hardly a big deal due to the novelties in ES6 such as [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). 
> 
> Also, mixins are not baked in ES6 class system, which is the only real shortcoming comparing to the conventional class declaration. Many modern add-ons already use ES7 decorators (experimental at the time of writing this guide). Alternatively, you can use the [react-mixin](https://github.com/brigand/react-mixin) library to enable mixins in ES6 classes for your React apps. 
****

So far we learned how to create a basic component. The major _woah_ moments are probably in dealing with JSX and ES.next. Before we _instantiate_ our Hello World, we'll try to get more personal and greet our user with their name. 

## Adding Variables in Style

In the next example we'll give our user a name and add a tiny bit of custom styling to our Ext JS and React components. We'll start with what we know best - Ext JS. 


```javascript
Ext.define('HelloUser', {
	extend: 'Ext.Component',
	user: 'John',
	cls: 'greeting',
	style: {
		border: '1px solid red'
	},
	initComponent: function () {
		this.html = 'Hello ' + this.user;
		this.callParent(arguments);
	}
});
```

For simplicity sake we named our default user **John**, instead of letting the name be assigned during instantiation. We expect the component to have a CSS class name **greeting** and force a red border. 

While Ext JS has a lot of the common operations with DOM planned out right inside the API, you'll have to use good ol' JavaScript in React. In fact, we'll be harnessing ES.next. 

```javascript
import React, { Component } from 'react';

class HelloUser extends Component {
  static defaultProps = {
    user: 'John'
  }

  render() {
    const { user } = this.props;
    const msgStyle = {
      border: '1px solid red'
    };
    return (
      <div className="greeting" style={msgStyle}>Hello {user}!</div>
    );
  }
}
```

Going from top to bottom, we notice `defaultProps`. Knowing that our class will receive properties, we are setting their defaults here. We've done the same thing in Ext JS inside the class declaration. Since we're using ES6 classes, we make sure we declare `defaultProps` as a **static** property. By the way, properties are called **props** in React. 

Inside of `render()` we see more of ES.next syntactic sugar. We already talked about destructuring, and here it is again. `cost { user } = this.props` is same as `var user = this.props.user`. With one caveat. `const` means it won't change inside the current scope. 

We also just created a style object `msgStyle`. It will be converted into a string automatically, similar to the Ext JS example. 

Let's skip the attributes inside of our `<div>` for now and move on to the `Hello {user}!` part. You're savvy enough to understand that `{user}` is a reference to our previously declared variable `user`. The value of `user` comes from `props`. If not supplied, then it defaults to `John`. As simple as prototypal inheritance.

Finally, our `<div>` attributes reveal a couple of "anomalies":

1. `className` instead of the usual `class`. You guessed it right, `class` is a reserved word in JavaScript. And that's not HTML, it's JSX. I'll explain how JSX is parsed in the next section.
2. The `style` attribute misses quotes. Quote are not to be used with variables denominated with curly braces. 

Our render function will return this value:

```html
<div class="greeting" style="border: 1px solid red;">Hello John!</div>
```

While the Component above will execute just fine, a general convention says we should define types for each property. Our only property (_prop_) is `user` and we expect it to always be a `String`. The React package comes with `PropTypes` object that helps us [validate input](https://facebook.github.io/react/docs/reusable-components.html).

The following update will do nothing but introduce property validation. 


```javascript
import React, { Component, PropTypes } from 'react';

class HelloUser extends Component {
  static propTypes = {
    user: PropTypes.string
  }

  static defaultProps = {
    user: 'John'
  }

  render() {
    const { user } = this.props;
    const msgStyle = {
      border: '1px solid red'
    };
    return (
        <div className="greeting" style={msgStyle}>Hello {user}!</div>
    );
  }
}
```

`propTypes` are also _static_ and look remarkable similar to `defaultProps`. The only difference is the value we will assign to the `user` property. In this case it's a String. Alternatively, if our component strictly depended on the `user` value type, we would change this to `PropTypes.string.isRequired`. Simple, effective. 

We created our first _smart_ component using React. `HelloUser` accepts a value for `user`, it knows the correct type to expect, and will show beautifully designed. The hard part is over. Time to render it!

## Using a Custom Component

There are a number of ways to instantiate Ext components. `Ext.create`, `Ext.createWidget`, `new`, or even automagically nested under `items` of an  `Ext.Container`, just to name a few. Either way, we would be using object notation. 

```javascript
Ext.create('HelloUser', {
	user: 'Amadeus',
	renderTo: document.body
});
```

React uses JSX so it creates a new tag. Not quite exactly, but it's easy to think of it in that way for starters. It should be an easy concept to grasp with a other modern frameworks, such as Angular and Polymer, doing it similarly. That said, we can act as if 'HelloUser` component was part of HTML (JSX). 

```javascript
React.render(
	<HelloUser user="Amadeus" />,
	document.body
);
```

`React.render` takes two arguments - the JSX part being one, followed by the rendering target. 

When transpiled, the render call will change form and become a pure JavaScript function:

```javascript
React.render(React.createElement(HelloUser, {user: "John"}), document.body);
```

We just defined and created our very own React component. That wasn't too difficult, was it? Despite JSX, the concept is remarkably similar to what you already know from Ext JS. JSX can be considered a replacement for object notation where custom components are specified as tags vs xtypes. 

The next chapter of this guide takes us to Component lifecycle. We are about to learn how state is tracked and how it triggers DOM updates.

