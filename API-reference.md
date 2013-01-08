> [Wiki](Home) ▸ [[API reference]]

### new Anglebars( *options* )

Create a new Anglebars instance.

* `options`
    
    * `el` **HTMLElement** or **string**
    the container element to render to, or the ID string. If unspecified, the instance will not render until you explicity call `anglebars.render`

    * `compiled` *object*
    a precompiled template, as returned from `Anglebars.compile`. If absent, Anglebars will compile the supplied template

    * `template` *string*
    a template