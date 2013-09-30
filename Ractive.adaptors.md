> [Wiki](Home) ▸ [[API Reference]] ▸ [[Ractive.adaptors]]

Adaptors are a way of teaching Ractive to communicate seamlessly with other libraries such as Backbone. This means that you can, for example, have some or all of your app's data handled by Backbone - including fetching from and saving to your server, validation, sorting, filtering and so on - but still build a reactive user interface using Ractive, without having to create custom View classes or adding a whole load of event binding code.

It's probably easier to show, rather than tell: [this example application](http://ractivejs.org/examples/backbone) uses Backbone models describing all the James Bond films. The [code for the Backbone adaptor is here](https://github.com/Rich-Harris/Ractive/blob/master/plugins/adaptors/Backbone.js).

*TODO...*