#Documentation

jundar.js is a small JavaScript library that is being designed to provide both a lightweight layer of abstraction over DOM elements and a component-based system for creating powerful, and scalable web applications.

##Installation
Installing jundar.js is really easy. All you have to do is download the jundar.js file and include it as a script in your web pages. If more people start using the library, I'll take a look into hosting it on a CDN.

##Introduction

jundar.js is somewhat similar to React.js in that it uses class-based components that are initialized from a map of properties and that know how to render themselves. However, jundar.js is not a framework. It doesn't make you use JSX or Babel or anything other than pure JavaScript, although if you wanted to use those tools with jundar.js, you certainly could. 

To show you how simple and powerful jundar.js is, let's write a few simple components and render them. You'll need to created a blank HTML file and link it with jundar.js. You can use the test.html file as a starter template if you want.

The first thing you'll want to do is to create a simple component class. It will need to inherit from the JundarEl class and will need to provide a method fur getting it's HTML layout. For example:

```javascript
//The cat component
function Cat(props)
{
    //Assign properties
    this.props = props;

    //Build the cat object and DOM elements
    this.build();
}

//Inherits from JundarEl
Cat.prototype = Object.create(JundarEl.prototype);

//Provides the HTML layout of a cat
Cat.prototype.getLayout = function(){
    return(
        `<span class="cat">I'm a cat.</span>`
    );
};

//Render the cat
let cat = new Cat({});
document.body.appendChild(cat.getElement());
```
The text "I'm a cat." should appear in the browser. 
All you did in this simple example was to create a cat component. The cat component knows what properties it should have and how to render itself based on those properties. In this case, we didn't even use any properties. Next, let's modify our cat class so that we can create cats with different names.

```javascript
Cat.prototype.getLayout = function(){
    return(
        `<span class="cat">I'm a cat. My name is ${this.props.name}</span>`
    );
};

//Render a cat with a name
let cat = new Cat({name: "Mr. Whiskers"});
document.body.appendChild(cat.getElement());
```
This is pretty cool, but it doesn't give us a way of modifying a cat's name later on. Changing the value of an object's property won't cause the element to be rerendered. Fortunately, jundar.js provides a way to manipulate DOM elements as object properties. Any HTML element in the object's layout string can have a "prop" attribute which will assign the JundarEl corresponding to that element to the object property whose name is the value of the "prop" attribute.

That sounds complicated, but it's really quite simple. The following example will show how to give the Cat object a "name" property and link that property with the DOM element that contains the cat's name.

```javascript
function Cat(props)
{
    ...
    //This will be the JundarEl that corresponds to the cat's name element in the DOM
    this.name = null;
    ...
}

Cat.prototype.getLayout = function(){
    return(
        `<span class="cat">
            I'm a cat. My name is 
            <span prop="name">${this.props.name}</span>
        </span>`
    );
};


//Render a cat with a name
let cat = new Cat({name: "Mr. Whiskers"});
document.body.appendChild(cat.getElement());

//But let's change the cat's name
cat.name.html("Fluffy");
```
Because of the span with `prop="name"`, the `cat.name` property now corresponds to that element. But it doesn't point to the DOM element directly, but to the JundarEl that is wrapping that DOM element. That's why we can use the handy `html(string)` function to set the element's innerHTML.