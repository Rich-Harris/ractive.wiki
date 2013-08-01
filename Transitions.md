> [Wiki](Home) ▸ [[Glossary]] ▸ [[Transitions]]

**Note: this is slightly out of date. Improved documentation coming soon!**

Transitions allow you to control how elements are first rendered and how they are removed from the DOM. They are added with `intro` and `outro` directives, which look like attributes within a template (but are not rendered to the DOM as attributes):

```html
<div intro='fadeIn'>This element will fade in gradually when it renders</div>
```

This works because (or rather, if) Ractive is able to find a `fadeIn` function on either [ractive.transitions](ractive.transitions %28instance%29) (i.e. instance-specific transitions) or [Ractive.transitions](Ractive.transitions %28global%29) (i.e. globally-available transitions).

A handful of [default transitions](Ractive.transitions %28global%29) are included, but it's easy to add your own.


## The transition API

Transition functions should look like this (for this example, we're making the transition globally available by adding it to [Ractive.transitions](Ractive.transitions %28global%29):

```js
Ractive.transitions.myTransition = function ( el, complete, params, info, isIntro ) {
  // `el` is the element we're transitioning
  // `complete` is a function which must be called once the transition is complete
  // `params` is any parameters defined in the template (see below)
  // `info` reports how many transitions have been initiated
  // `isIntro` is `true` if this is an intro transition, `false` otherwise
};
```

These arguments are explained below:

### el

Self-explanatory!

### complete

Since transitions are asynchronous by their nature, every transition **must** call the `complete` function once the transition is complete. Without doing so, callbacks passed to [[ractive.set()]], [[ractive.update()]] and [[ractive.teardown()]] won't get called, and elements with outro transitions won't be removed from the DOM.

### params

Your transition may support (or require) parameters. These can be expressed in the template with `intro-params` and `outro-params`:

```html
<div intro='flyIn' intro-params='{"from":"right","duration":{{duration}},"easing":"easeOut"}'>
  This will fly in from right to left over <code>duration</code> milliseconds, using the `easeOut` easing function.
</div>
```

If the parameters can be parsed with JSON.parse, they will be, otherwise they will be treated as a string.


### info

This is an object with a single property, `i`, indicating how many transitions have started in the current cycle ('cycle' meaning 'group of transitions initiated by a call to [[ractive.set()]], [[ractive.update()]], [[ractive.teardown()]] or to a mutator method on a [modified array](Array modification)').

This is useful if you want transitions to be staggered, for example:

```js
Ractive.transitions.myStaggeredTransition = function ( el, complete, params, info, isIntro ) {
  var delay = info.i * 20;

  // do any setup work, e.g. transforming or hiding the element

  setTimeout( function () {
    // do transition here, then call `complete`
  }, delay );
});
```

If you want to know the total number of transitions triggered in a cycle (for example to reverse the stagger order, or ensure that all transitions take place over a set time period), the easiest way is to use `setTimeout` with a delay of `0` - by the time the timeout executes, `info.i` will have reached the total:

```js
Ractive.transitions.myReversedStaggeredTransition = function ( el, complete, params, info, isIntro ) {
  var i = info.i;

  // do any setup work, e.g. transforming or hiding the element

  setTimeout( function () {
    var total = info.i, delay = ( total - i ) * 20;

    setTimeout( function () {
      // do transition here, then call `complete`
    }, delay );
  }, 0 );
});
```

### isIntro

Self-explanatory. Often allows you to use the same function for intros and outros - you just have to e.g. reverse the transition direction.

