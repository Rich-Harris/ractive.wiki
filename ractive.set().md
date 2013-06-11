> [Wiki](Home) ▸ [[API reference]] ▸ [[ractive.set()]]

Updates data and triggers a re-render of any mustaches that are affected (directly or indirectly) by the change.

A `set` [event](Events) will be fired with `keypath` and `value` as arguments (or `map`, if you set multiple options at once).

If data changes as a result of the `set()` call, any [[observers]] of affected [keypaths](Keypath) will be notified.

### ractive.set( keypath, value[, callback] )

* **keypath**  
    `String`  
    The location of the data we're changing, e.g. `user` or `user.name` or `user.friends[1]`

* **value**
    The value we're changing it to. Can be a primitive or an object (or array), in which case dependants of *downstream keypaths* will also be re-rendered (if they have changed)

* callback
    `Function`
    A function that will be called, with `ractive` as `this`, as soon as all transitions triggered by the change (i.e. elements being added or removed) are complete

### ractive.set( map[, callback] )

* **map**
    `Object`  
    A hash of `keypath: value` pairs, as above

* callback
    `Function`
    As above