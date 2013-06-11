> [Wiki](Home) ▸ [[API reference]]

### new Ractive( *options* )

Create a new Ractive instance using the following options (<b>bold</b> indicates required options).

* `options`
    
    * **`el`** *HTMLElement* or *string* or *collection*  
    the container element to render to, or a jQuery collection or string that points to said container element (see [valid selectors](notes/Valid-selectors.md)).

    * **`template`** *string* or *array* or *object*  
    the template to use. If this is a string, it must be valid (if meaningless, until rendered) HTML, otherwise this must be the output of [[Ractive.parse]].

    * `partials` *object*  
    a `key: value` hash, where `key` is the name of the partial (as referenced within templates as `{{>myPartial}}`), and `value` is either a valid template string or the output of [[Ractive.parse]]

    * `data` *object*  
    the data to initialise with

    * `transitions` *object*  
    a hash of transition functions, reference within templates using `intro` and `outro` attributes on elements. See also [[Ractive.transitions]]

    * `complete` *function*  
    a function that will be called when render is complete (i.e. all intro transitions have finished. If there are no intro transitions, this function will be called as soon as the instance is created)

    * `bindings` *object*  

    * `modifyArrays` *boolean*  
    Defaults to `true`. Whether or not to modify array mutator methods to enable frictionless data binding with lists (see [[array modification]]).

    * `twoway` *boolean*  
    Defaults to `true`. Whether or not two-way data binding is enabled (see [[two-way data binding]]).

    * `lazy` *boolean*  
    Defaults to `false`. If two-way data binding is enabled, whether to only update data based on text inputs on `change` and `blur` events, rather than any event (such as key events) that may result in new data

    * `debug` *boolean*  
    Defaults to `false`. Whether to print console messages to help debug applications.


    



## Instance methods