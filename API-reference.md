> [Wiki](Home) ▸ [[API reference]]

### new Ractive( *options* )

Create a new Ractive instance.

* `options`
    
    * **`el`** *HTMLElement* or *string* or *collection*
    the container element to render to, or a jQuery collection or string that points to said container element (see [valid selectors](notes/Valid-selectors.md)).

    * `compiled` *object*
    a precompiled template, as returned from `Ractive.parse`. If absent, Ractive will parse the supplied template

    * `template` *string*
    the template to use. This must be valid (if meaningless, until rendered) HTML

    * `partials` *object*
    a hash of strings representing partials (usage: `{ partial: 'I am a partial' }` -> `{{>partial}}`)

    



## Instance methods