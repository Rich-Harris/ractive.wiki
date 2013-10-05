> [Wiki](Home) ▸ [[API reference]] ▸ [[ractive.findAll()]]

This method is similar to [[ractive.find()]], with two important differences. Firstly, it returns a list of elements matching the selector, rather than a single node. Secondly, it can return a *live* list, which will stay in sync with the DOM as it continues to update.

Not all selectors can be used to get a live list - the selector must be a **tag name** or a **class name**. That's because live lists are generated with the `getElementsByTagName()` and `getElementsByClassName()` methods.

Non-live lists are generated with `querySelectorAll()`.


### ractive.findAll( selector[, live ] )
Returns a `NodeList`

* **selector**  
    `String`  
    A CSS selector representing the elements we want to be in our collection

* live  
    `Boolean`  
    Defaults to `false`. Whether to return a live nodelist or a static one. (For live nodelists, the selector must be a tag name or a class name.)