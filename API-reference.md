> [Wiki](Home) ▸ [[API reference]]

### new Ractive( *options* )

Create a new Ractive instance using the following options (**bold** indicates required options).

* `options`
    
    * **`el`** *HTMLElement* or *string* or *collection*
    the container element to render to, or a jQuery collection or string that points to said container element (see [valid selectors](notes/Valid-selectors.md)).

    * **`template`** *string* or *array* or *object*
    the template to use. If this is a string, it must be valid (if meaningless, until rendered) HTML, otherwise this must be the output of [[Ractive.parse]].

    * `partials` *object*
    a hash of strings representing partials (usage: `{ partial: 'I am a partial' }` -> `{{>partial}}`)

    



## Instance methods