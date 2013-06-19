> [Wiki](Home) ▸ [[API reference]] ▸ [[Ractive.parse()]]

Before templates can be used, they must be parsed. Parsing involves reading in a template string and converting it to a tree-like data structure, much like a browser's parser would.

The output of `Ractive.parse()` is an array or object (depending on whether the template contains [inline partials](Partials#inline-partials) or not). Here's an example:

```html
<div class='gallery'>
  {{#items}}
    <!-- comments get stripped out of the template -->
    <figure proxy-tap='select' intro='staggered'>
      <img class='thumbnail' src='assets/images/{{id}}.jpg'>
      <figcaption>{{description}}</figcaption>
    </figure>
  {{/items}}
</div>
```

...gets turned into...

```js
[{"t":7,"e":"div","a":{"class":"gallery"},"f":[{"t":4,"r":"items","f":[" ",{"t":7,"e":"figure","a":{"intro":"staggered"},"f":[{"t":7,"e":"img","a":{"class":"thumbnail","src":["assets/images/",{"t":2,"r":"id","p":4},".jpg"]}}," ",{"t":7,"e":"figcaption","f":[{"t":2,"r":"description","p":4}]}],"v":{"tap":"select"}}," "],"p":1}]}]
```

This contains everything Ractive needs to construct its bit of the DOM and set up data-binding, proxy event handlers, and transitions.

It's not designed to be human-readable or -editable, but rather to use as few bytes as possible. This is because you can pre-parse your templates (`Ractive.parse()` works in Node.js) to save every user's browser having to do it - this is particularly useful if you're [using RequireJS](Using-Ractive-with-RequireJS).

Wherever possible (in other words, with whichever bits of a template don't use Ractive-specific features), the template will be stored as plain HTML.

