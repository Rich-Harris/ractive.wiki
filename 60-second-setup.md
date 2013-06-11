> [Wiki](Home) ▸ [[60 second setup]]

Let's say you have a blank `index.html` page:

```html
<!doctype html>
<html lang='en-GB'>
<head>
    <meta charset='utf-8'>
    <title>My blank page</title>
</head>

<body>
    <h1>My blank page</h1>
</body>
</html>
```

Download the [latest released version of Ractive.js](https://raw.github.com/Rich-Harris/Ractive/master/Ractive.js) and put it in the same folder as `index.html`. Include it with a script tag just before the closing `</body>` tag:

```html
<body>
    <h1>My blank page</h1>

    <script src='Ractive.js'></script>
</body>
```

Then, add a container element to render a Ractive to:

```html
<body>
    <h1>My blank page</h1>

    <div id='container'></div>

    <script src='Ractive.js'></script>
</body>
```

There are a number of different ways to load templates. For now, the easiest way is to use another script tag. Because we're specifying a type other than `text/javascript`, it won't be parsed:

```html
<body>
    <h1>My blank page</h1>

    <div id='container'></div>

    <script id='myTemplate' type='text/ractive'>
        <p>{{greeting}}, {{recipient}}!</p>
    </script>

    <script src='Ractive.js'></script>
</body>
```

Everything is in place to create a Ractive. Add another script tag at the bottom:

```html
<body>
    <h1>My blank page</h1>

    <div id='container'></div>

    <script id='myTemplate' type='text/ractive'>
        <p>{{greeting}}, {{recipient}}!</p>
    </script>

    <script src='Ractive.js'></script>
    <script>
        var ractive = new Ractive({
            el: 'container',
            template: '#myTemplate',
            data: { greeting: 'Hello', recipient: 'world' }
        });
    </script>
</body>
```
