> [Wiki](Home) ▸ [[Glossary]] ▸ [[Magic mode]]

Normally, you would update data using [[ractive.set()]], [[ractive.animate()]], or the [array mutator methods](Array-modification).

If you're fortunate enough to be developing for modern browsers only, however, you have another option: magic mode. Magic mode uses ES5 accessors to allow you to do this:

```js
var model = { message: 'hello' };

var ractive = new Ractive({
  el: container,
  template: 'message: {{message}}',
  data: model
});

// instead of doing `ractive.set( 'message', 'goodbye' )`...
model.message = 'goodbye';
```

ES what?
--------

ECMAScript 5 is the current version of the language more commonly known as JavaScript. Most ES5 features are widely supported in all current browsers.

One feature in particular, `Object.defineProperty`, allows us to define *accessors*, which are functions that get called when you get or set the value of a property on an object. For those curious, [MDN has comprehensive docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty).

(If you have to support IE8, or particularly old versions of Firefox or Opera, you may as well stop reading unfortunately. There's a [compatibility table here](http://kangax.github.io/es5-compat-table/#Object.defineProperty). Don't be fooled by the 'yes' under IE8 - it's a broken implementation. Shocking, I know. Attempting to use magic mode in one of these browsers will cause Ractive to throw an error.)

