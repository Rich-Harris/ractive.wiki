> [Wiki](Home) ▸ [[Glossary]] ▸ [[Partials]]

A partial is a template snippet which can be inserted into templates, or indeed other partials. They help to keep templates uncluttered and easy to read. In this example, we're creating a `{{>thumbnail}}` partial:

```html
<!-- the main template -->
<div class='gallery'>
  {{#items}}
    {{>thumbnail}}
  {{/items}}
</div>
```

```html
<!-- the partial -->
<figure class='thumbnail'>
  <img src='assets/thumbnails/{{id}}.jpg'>
  <figcaption>{{description}}</figcaption>
</figure>
```

There are several ways to use partials.


### As an initialisation option

You can specify partials when you create a Ractive instance:

```js
ractive = new Ractive({
  el: myContainer,
  template: myTemplate,
  partials: { thumbnail: myThumbnailPartial }
  data: { items: myItems }
});
```

Here, `myThumbnailPartial` can be a [string template](Templates) or a [parsed template](Parsing).


### As a globally available partial

Equally, you can make partials globally available by adding them to [[Ractive.partials]]:

```js
Ractive.partials.thumbnail = myThumbnailPartial;
```

Again, this can be a string template or parsed template - if a string, it will be parsed when it first gets used and stored as a parsed template thereafter.


### As a script tag

This method is particularly convenient if you don't want to load templates via AJAX:

```html
<script id='thumbnail' type='text/ractive'>
  <figure class='thumbnail'>
    <img src='assets/thumbnails/{{id}}.jpg'>
    <figcaption>{{description}}</figcaption>
  </figure>
</script>
```

The `type` attribute isn't important, as long as it exists and isn't `text/javascript`. All that matters is that it's a script tag whose `id` attribute matches the name of the partial.

Internally, when a template requests the `{{>thumbnail}}` partial, Ractive will look for it on [[ractive.partials]], then [[Ractive.partials]], and if both of those fail it will then look for an element with an `id` of `thumbnail`. If it exists, it will parse its content and store it on [[Ractive.partials]], to make subsequent lookups quicker.


### Inline partials

It is also possible to embed partials within templates. Suppose you have a single `mainTemplate.html` file. You can define any partials within it by wrapping them in comments that follow this structure:

```html
<div class='gallery'>
  {{#items}}
    {{>thumbnail}}
  {{/items}}
</div>

<!-- {{>thumbnail}} -->
<figure class='thumbnail'>
  <img src='assets/thumbnails/{{id}}.jpg'>
  <figcaption>{{description}}</figcaption>
</figure>
<!-- {{/thumbnail}} -->
```

In this case, the `thumbnail` partial won't be globally available - it will only be available to Ractive instances that use this template.