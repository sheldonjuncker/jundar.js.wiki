#Documentation

**jundar.js** is a small JavaScript library that is being designed to provide both a lightweight layer of abstraction over DOM elements and a component-based system for creating powerful, and scalable web applications.

##Installation
Installing **jundar.js** is really easy. All you have to do is download the **jundar.js** file and include it as a script in your web pages. If more people start using the library, I'll take a look into hosting it on a CDN.

##Compatibility
**jundar.js** is built using ES6 features and thus it won't natively work in every web browser. But there are a lot of tools out there that will compile ES6 into earlier versions of the standard in such a way as to not affect the usage of the library while making it work in even the crappiest of browsers (hint: IE).

I have been developing this library in the latest version of Opera and everything works fine. I have not tested it yet in any other browsers, except for IE 11 in which it emphatically will not work. I imagine that it will work fine in the latest versions of Chrome and Firefox.

##Size
As I've said, **jundar.js** is really small. Currently it is less than 300 lines of pure JavaScript code and is fairly readable. It is my goal to keep the codebase as small as possible, hopefully never more than 500 lines.

##Dependencies
**jundar.js** has no dependencies other than VanillaJS and a browser/precompiler that is compatible with ES6.

##Issues
To be honest, I don't know of any issues yet. I'm sure I'll find them as I continue to use the library.
Also, I don't think that everything is necessarily designed as well as it could be. This library, while quite useful in my opinion, is definitely still a work in progress.

##Introduction
**jundar.js** is somewhat similar to React.js in that it uses class-based components that are initialized from a map of properties and that know how to render themselves. However, **jundar.js** is not a framework. It doesn't make you use JSX or Babel or anything other than pure JavaScript, although if you wanted to use those tools with **jundar.js**, you certainly could. 

To show you how simple and powerful **jundar.js** is, let's write a few simple components and render them. You'll need to created a blank HTML file and link it with **jundar.js**. You can use the test.html file as a starter template if you want.

The first thing you'll want to do is to create a simple component class. It will need to inherit from the `JundarEl` class and will need to provide a method fur getting it's HTML layout. For example:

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
This is pretty cool, but it doesn't give us a way of modifying a cat's name later on. Changing the value of an object's property won't cause the element to be rerendered. Fortunately, **jundar.js** provides a way to manipulate DOM elements as object properties. Any HTML element in the object's layout string can have a "prop" attribute which will assign the JundarEl corresponding to that element to the object property whose name is the value of the "prop" attribute.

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

So this covers the basics of how to create components, but it doesn't show how to use components with each other. Next, we'll create a second component that will use the Cat component that we already built. To do this, let's create a CoolPerson component as we know that all cool people have cats. The cool person will have two properties, one for their name and the other for their cat.

```javascript
//The person component
function CoolPerson(props)
{
    //Assign properties
    this.props = props;

    //The person's name
    this.name = null;

    //The cat component
    this.cat = null;

    //Build the person
    this.build();
}

//Inherits from JundarEl
CoolPerson.prototype = Object.create(JundarEl.prototype);

//Gets the layout of a person
CoolPerson.prototype.getLayout = function(){
    return(
        `<span class="person">
            I'm a person. My name is 
            <span prop="name">${this.props.name}</span>.
            Since I'm cool, I have a cat. This is my cat:<br>
            <Component class="Cat" prop="cat" name="${this.props.catName}" />
        </span>`
    );
};

//Render a new person and their cat
let person = new CoolPerson({name: "Bob", catName: "Mr. Whiskers"});
document.body.appendChild(person.getElement());
```
Embedding one component in another is fairly straightforward. You use a `<Component />` tag and specify the name of the component using it's class attribute. Just like any other DOM element, it's prop attribute associate's the component with the corresponding object property. And finally, any other attributes apart form class and prop will be passed as the property map when instantiating the component.

In this example, we passed to CoolPerson the necessary information to generate the Cat component, but what if we want to pass a Cat component directly? We can do that too and it's just as easy. We will still use a `<Component />` tag, but instead of assigning the name of the component to it's class attribute, we will assign the name of the property corresponding to the passed component. In order for **jundar.js** to be able to distinguish between class and property names, you will need to put a ':' before the name of the property. Now we'll rewrite the above example so that we can directly pass a Cat component when creating a CoolPerson.

```javascript
//The person component
function CoolPerson(props)
{
    //Assign properties
    this.props = props;

    //The person's name
    this.name = null;

    //The cat component
    this.cat = null;

    //Build the person
    this.build();
}

//Inherits from JundarEl
CoolPerson.prototype = Object.create(JundarEl.prototype);

//Gets the layout of a person
CoolPerson.prototype.getLayout = function(){
    return(
        `<span class="person">
            I'm a person. My name is 
            <span prop="name">${this.props.name}</span>.
            Since I'm cool, I have a cat. This is my cat:<br>
            <Component class=":cat" prop="cat" />
        </span>`
    );
};

//Render a new person and their cat
let mrWhiskers = new Cat({name: "Mr. Whiskers"});
let person = new CoolPerson({name: "Bob", cat: mrWhiskers});
document.body.appendChild(person.getElement());
```
That's it for the introduction to **jundar.js**. As you can see it's simple, straightforward, and powerful. While there is more that **jundar.js** can do, what you have just seen is the heart of the library.