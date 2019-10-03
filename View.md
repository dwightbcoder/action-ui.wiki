# `class` View

A view class with attached model that live-binds to [ui-view] elements and renders whenever model data changes

## Overview

```es6
class View {
    constructor( String name, String|Function html, Model|Object model ) {}
    Promise render() // Render html to matching `[ui-view]` elements
    // Static methods
    View create( Object options )
    View cache( View view ) // Cache this view by name
    View cache( String name ) // Retrieve a view from cache  
}
```

### Properties

```es6
String name  // View name
String html  // Processed view html
Model model  // View model
static Object options  // Global View options
```

### Options

* `bool verbose = false` When set to true verbose console logging will be enabled
* `bool autoCache = false` Whether to automatically cache new views
* `CustomEvent eventRender` The event that is triggered when views are rendered, default is `view.render`

Options can be set directly such as `View.options.verbose = true` or indirectly such as `View.options = { verbose: true }`

## Usage

### Basic
```es6
let view = new View('my-view', '<p>My View</p>')
view.render() // Renders the html to any [ui-view="my-view"] element
```

### Advanced
```es6
let model = new Model( { name: '' } )
let view = new View('my-view', model => '<p>Hello ' + model.name + '</p>', model )
model.name = 'Guest' // Changing the model data will automatically render the view
```

