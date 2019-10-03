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

## Usage