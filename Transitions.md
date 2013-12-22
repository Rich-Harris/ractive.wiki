> [Wiki](Home) ▸ [[Glossary]] ▸ [[Transitions]]

Transitions allow you to control how elements are first rendered and how they are removed from the DOM. They are added with `intro` and `outro` directives, which look like attributes within a template (but are not rendered to the DOM as attributes):

```html
<div intro='fade'>This element will fade in gradually when it renders</div>
```

This works because (or rather, if) Ractive is able to find a `fade` function on either [ractive.transitions](ractive.transitions %28instance%29) (i.e. instance-specific transitions) or [Ractive.transitions](Ractive.transitions %28global%29) (i.e. globally-available transitions).

To start using transitions, download them from the [[Plugins]] page.


## Creating transitions

All we need to do is create a function that receives a transition object, `t`. This function is called when a new element is added to the DOM (if it has an `intro="myTransition"` directive), and when that element is removed from the DOM.

Because transitions are generally asynchronous, we have to call `t.complete()` once they have finished.

```js
var myTransition = function ( t ) {
  if ( t.isIntro ) {
    // we're entering the DOM
  } else {
    // we're leaving the DOM
  }

  doSomeAsynchronousWork().then( t.complete );
};
```

## The transition object (`t`)

The `t` object has a few properties and methods designed to make creating transitions easier.

### Properties

* **`t.node`**  
The node that's entering or leaving the DOM

* **`t.isIntro`**  
Should be self-explanatory...

* **`t.name`**  
The name of the transition (in our example, 'myTransition')

* **`t.params`**  
Transition parameters (see below). You won't normally need this, as they are supplied as arguments to the function.


### Methods

* <b>`t.complete()`</b>  
You must call this within your transition function, otherwise Ractive has no idea whether a transition has finished or not

* <b>`t.getStyle(prop)`</b>  
    A convenient way to get a particular style property, or several properties simultaneously, for `t.node`. It uses `window.getComputedStyle()` (the [[legacy builds]] include a shim for old IE). If you pass a `String`, e.g. `t.getStyle('opacity')`, it will return the appropriate value; if you pass an `Array`, e.g. `t.getStyle(['width', 'height'])`, it will return an object with values mapped to property names.

    Prefixes are applied automatically, so do `t.getStyle('transform')`, not `t.getStyle('-webkit-transform') or whatever. You can use either camelcased or hyphenated styles ('backgroundColor' or 'background-color').

* <b>`t.setStyle(prop, value)`</b>  
    Sets a style on `t.node`, e.g. `t.setStyle('color', 'red')`, or several simultaneously e.g. `t.setStyle({opacity: 0, transform: 'scale(0)'})`. Again, you don't need to worry about prefixes, and you can use camelcased or hyphenated property names.

* <b>`t.animateStyle(props)`</b>  
    Animates to a map of properties, then calls `t.resetStyle()` and `t.complete()` automatically. You can control the duration and easing with `t.duration` and `t.easing` (this must be a [valid CSS easing property](http://cubic-bezier.com/#.17,.67,.83,.67)). **NB** this method's signature will be changed in future! See [this issue](TODO) for more info.

* <b>`t.resetStyle()`</b>  
    Resets the style of an element to how it was when you found it. It's good practice to call this at the end of an intro transition - in many transitions, you'll be animating *from* some intro state *to* the state that `t.node` was in when it entered the DOM, which means you'll have redundant inline styles which should be removed.

## An example

Let's create a `flash` transition that highlights objects green when they enter the DOM, and red when they leave. You can see the finished product at [this JSFiddle](TODO).

```js
Ractive.transitions.flash = function ( t ) {
  /* ... */
};
```

## Registering transitions

Now that we've made a transition, we need to make it available to Ractive. As with other plugins, we have a few options, depending on what we plan to do:

```js
// transition is available to all Ractive instances
Ractive.transitions.myTransition = myTransition;

// transition is available to a single Ractive instance:
ractive = new Ractive({
  el: 'body',
  template: template,
  transitions: {
    myTransition: myTransition
  }
});

// decorator is available to all instances of e.g. RactiveWithTransition:
RactiveWithTransition = Ractive.extend({
  transitions: {
    myTransition: myTransition
  }
});
```

