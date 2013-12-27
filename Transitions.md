> [Wiki](Home) ▸ [[Plugins]] ▸ [[Transitions]]

Transitions allow you to control how elements are first rendered and how they are removed from the DOM. They are added with `intro` and `outro` directives, which look like attributes within a template (but are not rendered to the DOM as attributes):

```html
<div intro='fade'>This element will fade in gradually when it renders</div>
```

This works because (or rather, if) Ractive is able to find a `fade` function on either [ractive.transitions](ractive.transitions %28instance%29) (i.e. instance-specific transitions) or [Ractive.transitions](Ractive.transitions %28global%29) (i.e. globally-available transitions).

To start using transitions, download them from the [[Plugins]] page.


## Creating transitions

We're going to create a `flash` transition, that flashes text green on intro, and red on outro. To skip ahead and see the result, [open the JSFiddle](http://jsfiddle.net/rich_harris/Hf2ea/).

All we need to do is create a function that receives a transition object, `t`. This function is called when a new element is added to the DOM (if it has an `intro="flash"` directive), and when that element is removed from the DOM.

Because transitions are generally asynchronous, we have to call `t.complete()` once they have finished.

```js
var flashTransition = function ( t ) {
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
The name of the transition (in our example, 'flash')

* **`t.params`**  
Transition parameters (see below). You won't normally need this, as they are supplied as arguments to the function.


### Methods

* <b>`t.complete()`</b>  
You must call this within your transition function, otherwise Ractive has no idea whether a transition has finished or not

* <b>`t.getStyle(prop)`</b> *or* <b>`t.getStyle(props)`</b>  
    A convenient way to get a particular style property, or several properties simultaneously, for `t.node`. It uses `window.getComputedStyle()` (the [[legacy builds]] include a shim for old IE). If you pass a `String`, e.g. `t.getStyle('opacity')`, it will return the appropriate value; if you pass an `Array`, e.g. `t.getStyle(['width', 'height'])`, it will return an object with values mapped to property names.

    Prefixes are applied automatically, so do `t.getStyle('transform')`, not `t.getStyle('-webkit-transform')` or whatever. You can use either camelcased or hyphenated styles ('backgroundColor' or 'background-color').

* <b>`t.setStyle(prop, value)`</b> *or* <b>`t.setStyle(props)`</b>  
    Sets a style on `t.node`, e.g. `t.setStyle('color', 'red')`, or several simultaneously e.g. `t.setStyle({opacity: 0, transform: 'scale(0)'})`. Again, you don't need to worry about prefixes, and you can use camelcased or hyphenated property names.

* <b>`t.animateStyle(prop, value, options, complete)`</b>  
    Animates to a map of properties, then calls `t.resetStyle()` and `t.complete()` automatically. You can control the duration and easing with `t.duration` and `t.easing` (this must be a [valid CSS easing property](http://cubic-bezier.com/#.17,.67,.83,.67)). **NB** this method's signature will be changed in future! See [this issue](https://github.com/RactiveJS/Ractive/issues/340) for more info.

* <b>`t.resetStyle()`</b>  
    Resets the style of an element to how it was when you found it. It's good practice to call this at the end of an intro transition - in many transitions, you'll be animating *from* some intro state *to* the state that `t.node` was in when it entered the DOM, which means you'll have redundant inline styles which should be removed.


## Parameters

Users of your transition can pass parameters like so:

```html
<p intro='flash:{duration:{{transitionDuration}},color:"blue"}'>this text will flash blue on intro</p>
```

In this case, the transition function's second argument will be an object with a `duration` property, whose value is whatever `transitionDuration` is at the time the transition happens, and a `color` property whose value is `"blue"`.

By convention, if a user passes a single numeric argument, or the string 'fast' or 'slow', it should be treated as a duration:

```html
<p intro='flash:500'>this text will flash green (default colour) for 500 milliseconds</p>
<p intro='flash:fast'>this text will flash for 200 milliseconds</p>
<p intro='flash:slow'>this text will flash for 600 milliseconds</p>
```

## Our example flash transition

You can see the finished product at [this JSFiddle](http://jsfiddle.net/rich_harris/Hf2ea/).

```js
flashTransition = function ( t, params ) {
  var color, duration;

  // First, we need to know how long the transition should last
  if ( typeof params === 'number' ) {
    // Support e.g. `intro="flash:600"`
    duration = params;
  } else if ( typeof params === 'string' ) {
    // Support e.g. `intro="flash:slow"`
    if ( params === 'fast' ) {
      duration = 200;
    } else if ( params === 'slow' ) {
      duration = 600;
    } else {
      duration = 400;  // 400 milliseconds is default
    }
  } else {
    // Support e.g. `intro="flash:{duration:300}"`
    params = params || {};
    duration = params.duration || 400;  // 400 milliseconds is default
  }

  // Then, we execute the transition itself
  color = params.color || ( t.isIntro ? 'rgb(0,255,0)' : 'rgb(255,0,0)' );

  t.setStyle( 'color', color );

  // After the specified duration, reset the style (if we're introing)
  // then call `t.complete()` to signal that we've finished
  setTimeout( function () {
    if ( t.isIntro ) {
      t.resetStyle();
    }

    t.complete();
  }, duration );
};
```

## Registering transitions

Now that we've made a transition, we need to make it available to Ractive. As with other plugins, we have a few options, depending on what we plan to do:

```js
// transition is available to all Ractive instances
Ractive.transitions.flash = flashTransition;

// transition is available to a single Ractive instance:
ractive = new Ractive({
  el: 'body',
  template: template,
  transitions: {
    flash: flashTransition
  }
});

// decorator is available to all instances of e.g. RactiveWithTransition:
RactiveWithTransition = Ractive.extend({
  transitions: {
    flash: flashTransition
  }
});
```

## Sharing your transitions

If you create a transition that you find useful, other developers probably will too. Share it! An easy way to get started is to use the [plugin template](https://github.com/RactiveJS/Plugin-template), which uses [Grunt](htp://gruntjs.com) and walks you through the steps necessary to create a plugin with a demo page.

Once you're ready to share it with the world, ping [@RactiveJS](http://twitter.com/RactiveJS) on Twitter. Thanks!