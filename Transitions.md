> [Wiki](Home) ▸ [[Glossary]] ▸ [[Transitions]]

Transitions allow you to control how elements are first rendered and how they are removed from the DOM. They are added with `intro` and `outro` directives, which look like attributes within a template (but are not rendered to the DOM as attributes):

```html
<div intro='fadeIn'>This element will fade in gradually when it renders</div>
```

This works because (or rather, if) Ractive is able to find a `fadeIn` function on either [[ractive.transitions]] (i.e. instance-specific transitions) or [[Ractive.transitions]] (i.e. globally-available transitions).

A handful of default transitions are included, but it's easy to add your own.


## The transition API

Transition functions should look like this (for this example, we're making the transition globally available by adding it to [[Ractive.transitions]]:

```js
Ractive.transitions.myTransition = function ( el, complete, params, transitionInfo, isIntro ) {
  // `el` is the element we're transitioning
  // `complete` is a function which must be called once the transition is complete
  // `params` is any parameters defined in the template (see below)
  // `transitionInfo` reports how many transitions have been initiated
  // `isIntro` is `true` if this is an intro transition, `false` otherwise
};
```

These arguments are explained below:

### el

### complete

### params

### transitionInfo

### isIntro




