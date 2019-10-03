# `class ViewFile extends View`

Dynamically fetch View content from an external file

## Overview

See parent class [View](./View) documentation for inherited methods and properties.

```es6
constructor( String name ) // Will use name as file and automatically create the view model
constructor( String name, String file ) // Model is automatically created
constructor( String name, String file, Model|Object model )
Promise fetch() // Used internally to fetch the external view file, can be manually invoked to force pre-load
```

### Properties
```es6
String file      // The view file name without path or extension, such as `"sidebar"`
String fileName  // The file name with extension, such as `"sidebar.html"`
String fullPath  // The full path and file name with extension, such as: `"view/sidebar.html"`
```

### Options
* `String basePath = 'view/'` The base path view files are located
* `String extension = 'html'` The view file name extension

## Usage

Whenever a view's model changes all elements matching `[ui-view="{name}"]` will have their content updated.

You can also trigger this manually using `view.render()`

```es6
let model = new Model( { username: 'Guest' } )
let view = new ViewFile('sidebar', 'sidebar', model )
model.username = 'John Doe' // Trigger loading and rendering of the view
```

_or_

```es6
let view = new ViewFile('sidebar')
view.model.username = 'John Name' // Since the model was not manually specified `username` starts as `undefined`
```

Unless explicitly fetched using `view.fetch()` external files will not be loaded until `render()` is triggered