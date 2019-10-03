# `class ViewHandlebars extends ViewFile`

A [Handlebars](http://handlebarsjs.com) powered [View](./View) that handles external template files, preloaded pre-compiled templates, and manual templates.


## Overview

See parent class [ViewFile](./ViewFile) documentation.


## Options

* `extension = 'hbs'` The handlebars template extension to append to view names

For example to use templates with a `".handlebars"` extension you would use:
`ViewHandlebars.options.extension = 'handlebars'`

## Usage

### Embedded templates
#### Direct
```es6
let view = new ViewHandlebars('sidebar')
view.html = '<p>Welcome {{username}}</p>'
view.model.username = 'Guest'
```
#### DOM
```es6
let view = new ViewHandlebars('sidebar')
view.html = document.getElementById('#sidebar-hbs').innerHTML
view.model.username = 'Guest'
```

### External templates
```es6
let view = new ViewHandlebars('sidebar') // Default full path would be `view/sidebar.hbs`
view.model.username = 'Guest' // Will trigger the view to load and render into any [ui-view="sidebar"] elements
```

### Precompiled templates

If you have precompiled all of your templates, such as with the command:
```bash
npx handlebars view/ -f view.precompiled.js -e has
```

After loading the precompiled js any template will be automatically used instead of fetched from external files.
```html
<script src="view.precompiled.js"></script>
```

#### Recommendation for handling [Partials](http://handlebarsjs.com/partials.html)

Either store all partials in a `partial/` folder or include `"partial"` in the file name, then run this code:
```es6
// Add any template with "partial" in the name to Handlebars.partials
Object.entries(Handlebars.templates).forEach(([k, v]) => { if ( k.indexOf('partial') != -1 ) Handlebars.partials[k] = v })
```

Alternatively you can simply assign all templates to partials but it is not recommended:
```es6
Handlebars.partial = Handlebars.templates
```