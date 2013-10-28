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
Ractive.transitions.myTransition = function ( el, complete, params, isIntro ) {
  // `el` is the element we're transitioning
  // `complete` is a function which must be called once the transition is complete
  // `params` is any parameters defined in the template (see below)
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


### isIntro

Self-explanatory. Often allows you to use the same function for intros and outros - you just have to e.g. reverse the transition direction.

