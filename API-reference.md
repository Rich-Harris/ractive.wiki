> [Wiki](Home) ▸ [[API reference]]

### new Anglebars( *options* )

Create a new Anglebars instance.

* `options`
    
    * `el` **HTMLElement** or **string**
    the container element to render to, or the ID string. If unspecified, the instance will not render until you explicity call `anglebars.render`

    * `compiled` *object*
    a precompiled template, as returned from `Anglebars.compile`. If absent, Anglebars will compile the supplied template

    * `template` *string*
    the template to use. This must be valid (if meaningless, until rendered) HTML

    * `partials` *object*
    a hash of strings representing partials (usage: `{ partial: 'I am a partial' }` -> `{{>partial}}`)

    * `compiledPartials` *object*
    a hash of compiled partials, as returned from `Anglebars.compile`. If absent, Angebars will compile `partials` automatically (if supplied)

    



## Instance methods