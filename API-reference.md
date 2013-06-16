> [Wiki](Home) ▸ [[API reference]]

### ractive = new Ractive( *options* )

Create a new Ractive instance. See [[Initialisation options]] for a breakdown of the available (and required) options.

Create a new Ractive instance using the following options (<b>bold</b> indicates required options).
    
* <b>el</b>  
    `HTMLElement` or `String` or jQuery-like collection  
    the container element to render to, or a jQuery collection or string (see [valid selectors](notes/Valid-selectors.md)).

* <b>template</b>  
    `String` or (if [[preparsing]]) `Array` or `Object`  
    the template to use. If this is a string, it must be valid (if meaningless, until rendered) HTML, otherwise this must be the output of [[Ractive.parse]].

* partials  
    `Object`  
    a `key: value` hash of partials that are specific to this instance, where `key` is the name of the partial (as referenced within templates as `{{>myPartial}}`), and `value` is either a valid template string or the output of [[Ractive.parse]]. See also [[Ractive.partials]].

* data  
    `Object`  
    the data to initialise with

* transitions  
    `Object`  
    a hash of transition functions specific to this instance, referenced within templates using `intro` and `outro` attributes on elements. See also [[Ractive.transitions]]

* complete  
    `Function`  
    a function that will be called when render is complete (i.e. all intro transitions have finished. If there are no intro transitions, this function will be called as soon as the instance is created)

* bindings  
    `Array`  
    See [[Bindings]]

* modifyArrays  
    `Boolean`  
    Defaults to `true`. Whether or not to modify array mutator methods to enable frictionless data binding with lists (see [[array modification]]).

* twoway  
    `Boolean`  
    Defaults to `true`. Whether or not two-way data binding is enabled (see [[two-way data binding]]).

* lazy  
    `Boolean`  
    Defaults to `false`. If two-way data binding is enabled, whether to only update data based on text inputs on `change` and `blur` events, rather than any event (such as key events) that may result in new data

* debug  
    `Boolean`  
    Defaults to `false`. Whether to print console messages to help debug applications.


TODO... parse options (sanitize etc)

## Instance methods

* [[ractive.set()]]
* [[ractive.animate()]]
* [[ractive.get()]]
* [[ractive.update()]]
* [[ractive.teardown()]]
* [[ractive.observe()]]
* [[ractive.on()]]
* [[ractive.off()]]
* [[ractive.fire()]]
* [[ractive.bind()]]
* [[ractive.unbind()]]


## Static methods

* [[Ractive.extend]]
...more to come...

## Shared properties

* [[Ractive.transitions]]
...more to come...