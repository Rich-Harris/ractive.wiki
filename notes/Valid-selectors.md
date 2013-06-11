> [Wiki](Home) ▸ [[Notes]] ▸ [[Valid selectors]]

### Valid selectors

When creating a new Ractive instance, the `el` option can be an element, a jQuery (or equivalent) collection, or a string.

If it's a string, it will first be treated as an ID. If there are no elements on the page whose ID matches the string, Ractive will treat the string as a CSS selector (if you're supporting legacy browsers, you will need to bring your own `document.querySelector` polyfill. [Here's one](https://github.com/termi/CSS_selector_engine). I haven't tried it).