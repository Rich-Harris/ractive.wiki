> [Wiki](Home) ▸ [[API Reference]] ▸ [[Ractive.eventDefinitions]]

If you're using [proxy events](Events#proxy-events), you can either use the standard DOM events that an element can listen to (e.g. `click`, `mouseover`, `touchmove`, `load`, whatever) or you can use custom event definitions.

These allow you to define more complex events than the native ones, but still treat them as first class citizens. For example the `tap` event abstracts away differences between mouse and touch interfaces, eliminating the 300ms delay users would experience on a touch device if you were only listening for `click` events:

```html
<a class='button' proxy-tap='select'>Tap me!</a>
```

You could also use the event definition API to normalise browser behaviour (e.g. with `mouseenter` and `mouseleave`, which are handy and widely-used events, but non-standard ones), or to implement swiping and other gestures.

Future versions of Ractive may include more event definitions 'out of the box' - for now, there is just the `tap` event.


## The event definition API

When Ractive sees a `proxy-[eventName]` directive, it first looks in `Ractive.eventDefinitions]` for an `[eventName]` property, and if it finds one it *applies the definition*. (If not, it assumes that `[eventName]` refers to a native DOM event.)

Let's define a `longpress` event, which 

```js
Ractive.eventDefinitions.longPress = function ( el, fire ) {
  // el is the 