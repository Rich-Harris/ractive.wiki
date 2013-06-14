> [Wiki](Home) ▸ [[Glossary]] ▸ [[Expressions]]

Expressions allow you to use logic within a template. At their simplest, that may just mean a basic arithmetic operation, such as converting to percentages, or making your [index references](Mustaches#index-references) start at 1 rather than 0:

```html
<div class='bar-chart'>
  {{#bars:i}}
    <div style='width: {{( value * 100 )}}%;'>{{( i + 1 )}}</div>
  {{/bars}}
</div>
```

Or it could mean formatting a currency so that `1.79` renders as `£1.79p`:

```html
<p>Price: <strong>{{( format( price ) )}}</strong></p>
```

Or it could mean adding a class based on some condition:

```html
<a class='button {{( active ? "on" : "off" )}}'>switch</a>
```

Or it could mean filtering a list to exclude certain records:

```html
<ul>
{{#( exclude( list, 'N/A' ) )}}
  <li>{{author}}: {{title}}</li>
{{/()}}
</ul>
```

These are all examples casually plucked from the air - whether they would be useful or not in real life depends on what you're trying to do. The point is that you can include more of your view logic at the declarative layer - the template - where it's easier to *reason about*.


## Valid expressions

These are, of course, JavaScript expressions. Almost any valid JavaScript expression can be used, with a few exceptions:

* No assignment operators (i.e. `a = b`, `a += 1`, `a--` and so on)
* No `new`, `delete`, or `void` operators
* No function literals (i.e. anything that involves the `function` keyword)
* No regular expression literals (this may change in future!)

Aside from a subset of global objects (e.g. `Math`, `Array`, `parseInt`, `encodeURIComponent` - full list below), any references must be to properties (however deeply nested) of the Ractive instance's data, rather than arbitrary variables. Reference resolution follows the [normal process](Resolutions).

## Supported global objects

* `Array`
* `Date`
* `JSON`
* `Math`
* `NaN`
* `RegExp`
* `decodeURI`
* `decodeURIComponent`
* `encodeURI`
* `encodeURIComponent`
* `isFinite`
* `isNaN`
* `null`
* `parseFloat`
* `parseInt`
* `undefined`