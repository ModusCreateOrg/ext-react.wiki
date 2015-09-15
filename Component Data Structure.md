# Component Data Structure

We can hardly create a useful application without having data manipulate user interfaces. Data is instrumental to rendering functional React components. As such it comes in multiple shapes and flavors, all of which we will take a good look at in this hands-on tutorial.

Make sure to clone the [sample repo](https://github.com/ModusCreateOrg/ext-react). Even though most of the content below is simple to follow, it will be much easier to understand if you play with the newly learned features.

The [List example](https://github.com/ModusCreateOrg/ext-react/tree/master/app/examples/component-data-models/10-list) is particularly useful as it encapsulates this entire article. Without further ado, I present you the...


## Three Data Models

React components know of three models of data: 

* **Properties** for data input
* **State** for managing component updates
* **Context** for sharing state with nested (child) components

Each of the three types is special and has it's own rules. 

## Properties
Properties are a way to retrieve state data directly from the parent component. Containers pass properties with respective values to a child component directly from parent's `render()` function as a way of initial configuration. 

When using JSX, properties are assigned similar to HTML properties.

```javascript
<CustomComponent myProperty="foo" />
```

In this example, `CustomComponent` is the component that receives property `myProperty` with value `foo`. 

Properties can come in any available JavaScript type. Usually they we'll reference the value with curly braces. 

```javascript
class SmartField extends React.Component {
	render() {
	  function callback(event) {
	    console.log(event.target.value);
	  }
	
	  return <input onChange="{callback}" />;
	}
}
```

Note that above example will execute `callback` function in **global scope**. If we used the ES5 compliant `React.createClass` method of creating custom components, _autobinding_ would have taken care of scoping. In ES6 we use _arrow functions_.

```javascript
class SmartField extends React.Component {
	onValueChange(event) {
	  console.log(event.target.value);
	}

	render() {
	  return <input onChange="{event => this.onValueChange(event)}" />;
	}
}
```

Unlike the previous example where `callback` was just a _function_, now we're using a _method_. This is why scoping is important to us. 

`onChange` event will call the anonymous arrow function with argument `event`. Since arrow functions inherit scope of, `this` will reference the scope of the current component instance. Magical and beautiful. 

Sometimes we will have a larger number of parameters to send to a component. Sure, we can just list them all. But we can also leverage the _spread operator_. Array spread is supported in ES6 and object spread is proposed for ES7. 

```javascript
const props = {
  name: 'John Smith',
  email: 'anonymous@smithyjohn.com',
  twitter: '@MyParentsWereCreative',
  onClick: e => console.log(e)
};

const cmp = <CustomComponent {...props} email="smithyjohn@email.com" />;
```

Lots of interesting things happening here. We defined object `props` with values. On of the values is an arrow function. When we instantiated our `CustomComponent` we used spread operator `{...props}` which applied all keys of the `props` object as properties, with respective values. This can be particularly useful in real world apps where data drives UIs. 

We also added an extra property `email` to our component. More interestingly, email is a duplicate property as it also exists in the `props` object. Because **props are written from left to right**, the rightmost takes precedence and overrides any duplicate to the left. That's why this will happen:

```javascript
console.log(cmp.email); // smithyjohn@email.com
```

In the opposite scenario we can make sure that object `props` overrides dupes. 

```javascript
const cmp = <CustomComponent email="smithyjohn@email.com" {...props} />;
console.log(cmp.email); // anonymous@smithyjohn.com
```

Assigning properties to a component is analogous to assigning properties to an object. However, properties would be useless if we couldn't make use of them for within our component. 

```javascript
import React, { Component } from 'react';

class CustomComponent extends Component {
	render() {
		return <div>{ this.props.name }</div>
	}
}
```

Properties become members of `this.props`, a Plain Old JavaScript Object (_POJO_) that we can easily access when defining the class. Here we decided to simply output `name` from `this.props` inside the `render()` method.  

----
>
> As of React 0.14 RC1, `this.props` object is made immutable for the component that owns it. You should never change the values of a property from within the component itself. Parent components can normally modify properties as needed. 
____

While it's logically ok to bluntly assign whatever properties to a component, it's a good practice to take an extra minute to define expected properties. `React.Component` superclass is equipped with a _static_ property named `propTypes`. It's an object that we use to list all expected properties. 

Listing properties is not enough. We should also specify a property's type. For this we have `React.PropTypes`, also an object containing a function for each type. Before I list possible types, I want you to pay attention to case: `propTypes` vs `React.PropTypes`. It's an old OOP convention to name class members in _camelCase_. 

Besides defining value type, PropTypes can also make property required with a chained `isRequired` function. The next example will cover a few possible scenarios. 

```javascript
import React, { Component, PropTypes } from 'react';

class CustomComponent extends Component {
	static propTypes = {
		name: PropTypes.string,
		gender: PropTypes.oneOf('m', 'f'),
		filter: PropTypes.instanceOf(RegExp),
		clickHandler: PropTypes.func.isRequired
	}
	
	render() {
		const { clickHandler, name } = this.props;
		return <div onClick="clickHandler">{ name }</div>
	}
}

```

The main purpose of this example is to showcase `propTypes`, rather than doing anything useful in `render()`. So let's talk about these interesting types:

* `name`: We expect this field to be a string. However, existence of `name` is not mandatory. 
* `gender`: We expect gender to be either `m` or `f`
* `filter`: This may be filter used in a query field. If we expect a Regular Expression, we'd make sure this value is an instance of `RegExp`
* `clickHandler`: Executes on mouse click so we better make sure it's a function. And to safeguard against executing an `undefined` value, we'll makme it required with `isRequired` appended to `PropTypes.func`. 

----
> Available `PropTypes`:
>
> `any`, `array`, `arrayOf()`,  `bool`, `element`, `func`, `instanceOf()`, `node`, `number`, `object`, `objectOf()`, `oneOf()`, `oneOfType()`, `shape()`, `string`
>
----

It's worth mentioning that we went a step forward in the previous example and used _destructuring_ to extract `clickHandler` and `name` from `this.props`. 

```javascript
const { clickHandler, name } = this.props;

// same as
var clickHandler = this.props.clickHandler,
    name = this.props.name;
```

But what if `name` wasn't supplied to our component? Do we really want to show text `undefined` in our application? Absolutely not! We will fight that with `defaultProps`, also a _static_ property of our component's.

```javascript
import React, { Component, PropTypes } from 'react';

class CustomComponent extends Component {
	static propTypes = {
		name: PropTypes.string,
		gender: PropTypes.oneOf('m', 'f'),
		filter: PropTypes.instanceOf(RegExp),
		clickHandler: PropTypes.func.isRequired
	}
	
	static defaultProps = {
		name: 'Unknown User'
	}
	
	render() {
		const { clickHandler, name } = this.props;
		return <div onClick="clickHandler">{ name }</div>
	}
}

const cmp = <CustomComponent clickHandler="console.log.bind(console)" />;
// <div>Unknown User</div>

```

Without supplying a name to this component, the default value will kick in and the rendered result will be _Unknown User_. Isn't that difficult, is it?

Property values are easy to set. Nonetheless, they are just as easy to **update**. A parent component can simply substitute a value to force an update of our component, meaning re-evaluation of content differences in virtual DOM. Changing property values is a very frequent operation in real-world data-driven apps, as long as it comes from component's **parent**, not the component itself. 

| Updating a property from the outside will trigger component update. |
---

In this section we demystified on of the data _models_ of React components - properties. We learned that properties are used for data input. We are ready to move on to _state_ and learn how it differs from properties.


## State
As we already covered, properties receive initial data from parent components.  Even if they can change as dictated from the parent container, properties don't manage component's _state_. For that we have a dedicated state object. 

State is a very intimate data model owned and managed by the component itself. Components are not aware of another component's state and they don't influence one another's directly.

As a data model, state is entirely separate from properties. It even belongs to a separate object named `this.state`. 

Do's and Don'ts of **state**:

* You should never copy property values to state
* Don't store computed state values back to state

State brings an additional complexity to components so it's good that state is actually _optional_. With that in mind, we recognize two types of components:

* Stateful or _smart_ components
* Stateless or _dumb_ components

Knowing when to use each is extremely important. Make sure to visit the chapter that speaks to **Stateful vs Stateless Components (TBD)**.


| Updating state will trigger component update |
----

OK, but why would state bring complexity? Simply because every change in state triggers a component update. The entire component together with its children will re-render and then React has to figure out the diffs, if any, to apply to the real DOM. We should rather invest those cycles in a smoother User Experience.

**Component Lifecycle (TBD)** sheds more light on how to prevent unwanted component updates due to state change. 

Our next example builds on top of what we learned about properties so we'll skip the initial _Hello World_.

```javascript
class SmartField extends React.Component {
	render() {
	  return (
	  	<label>
	  		<input onChange="{event => this.onValueChange(event)}" /;
	  		<span>{ this.state.value }</span>
	  	</label>
	}
	
	onValueChange(event) {
		this.setState({
			value: e.target.value
		});
	}
	
	state = {
		value: '',
		dataToFilter: ['Toyota', 'BMW', 'Ford']
	}
}
```

Using state is entirely analogous to props. Inside `render()` method we show `value` from `this.state.value`. Nothing revolutionary here. But where will value come from?

Initially our `value` will be an empty string `''`. How do I know that? It's defined in `state` object right at the bottom of this component class. Note how `state` parameter is not _static_ as it was the case with props. This clue further enforces the aforementioned principle that dictates props to be immutable unlike state from within the component itself. 

Right above that span tag is an input field. Method `onValueChange` will be fired with every keystroke. Stepping into that method we see that we actually update state using the 'this.setState' method. This setter won't update the entire state object, just the keys that are supplied to it, in this case `value`. 

Now pay attention to `state.dataToFilter`. It's an array. In order to trigger component update, we will have to replace the array as such:

```javascript
// will update component
this.setState({
	dataToFilter: ['Toyota', 'BMW', 'Ford', 'Peugeot']
});
```

In contrast, pushing Peugeot to the list won't be registered. 

```javascript
// Component will never know the state was updated
this.dataToFilter.push('Peugeot');
```

We stormed through state like champs. I know it wasn't mentally challenging, but I hope you'll remember a couple of important points:

* Components use state to manage UI updates internally
* Properties should not be copied to state

With this we can say that we own all the tools to manage the UI of our data driven apps. 


## Context
Context is a way to make data transparent to child components, no matter how deep in the hierarchy. While it sounds similar to properties, context behaves differently in the following ways:

* Changes in context will not trigger component update
* Components that want to gain access to context need to explicitly specify the needed pieces of data
* Context is updated only when a child component requests for a value

| Updating context will not trigger component update. |
----

 The key is allowing _access_ to data (_pull_) versus propagating change the components (_push_). Sort of the opposite of the event logic.
 
----
>
> **How React Router uses `context`**
> 
> React Router v1.0 is essentially a wrapper around **history** which is another library from the same authors that specializes on managing browser history. The Router uses context to expose the active `history` instance, amongst other data, which makes it easy to gain access to essential routing information and to navigate the app programmatically in child components. 
>
-----

The aforementioned [List example](https://github.com/ModusCreateOrg/ext-react/tree/master/app/examples/component-data-models/10-list) will serve great to illustrate context usage. Take a look at `ListContainer` for starters. 

```javascript
import React, { Component, PropTypes } from 'react';

export default class ListContainer extends Component {
  static childContextTypes = {
    filter: PropTypes.instanceOf(RegExp)
  }

  getChildContext() {
    return {
      filter: this.state.filter
    };
  }
  
  onFilterChange(ev) {
    const { value } = ev.target;
    this.setState({filter: new RegExp(`(${value})`, 'ig')});
  }
  
  //...
}
```

This component decides to share the value of `filter` with its child components. The children will use this information to format results based on filter value - in other words, bold filter content in the filtered-out list items. 

To make context work, we need to define some data types. Yet another _static_ named `childContextTypes` and it works just the same as `propTypes`. 

The `onFilterChange()` method sets filter to state as a regular expression. Knowing that, we will make sure to annotate filter type as `PropTypes.instanceOf(RegExp)` - an instance of the `RegExp` constructor. 

As of now, `ListContainer` is able to inform its children of the value of `filter` whenever they request for it. We will observe how a child obtains context values from a parent from within `ListItem`. 

```javascript
export default class ListItem extends Component {
  static contextTypes = {
    filter: PropTypes.instanceOf(RegExp).isRequired
  }
  
  render() {
    const { text, onClick } = this.props;
    const { filter } = this.context;

    return (
      <div className="listitem" onClick={onClick}>{text} ({filter})</div>
    );
  }
}
```

You will immediately recognize this bit of code. It's almost identical to what we saw in previous cases. While parents define `childContextTypes`, children define `contextTypes`. 

Children can inherit context from multiple parent components. They can also select a subset of all the possible context types, based on the functionality needed. 

`render()` function accessed the value of `filter` through `this.context` object. That object will only have available those properties specified in `contextTypes`. 

Context data follows patterns similar to properties and state. The major difference is that child components need to specify which properties to inherit from an ancestor, no matter how deep the hierarchy. Likewise, ancestors define exactly what context data is shared to the children. 

## Conclusion

These are the basics of properties, state, and context in React components. It is extremely likely that you will use at least one of these data models in every single React component that you write from now on. 

With a little imagination and creativity, you could use properties, state, and/or context to create amazing reusable abstracts, libraries, and reusable components. 