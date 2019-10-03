# Utility Functions

## Overview

```es6
void deepAssign( Object target, Object source ) // Recursively map source data to target
Request requestFromElement( Element element )   // Create a Request object from a Form or Link element
FormElement form( Element element )             // Return an elements form or itself if it is a form
String capitalize( String str )                 // Capitalize the first letter of a string
String camelCase( String str )                  // Convert string to camelCase
```


## Usage

```es6
import { Util } from 'dist/es6/index.js'
let data = { id: 0 }
Util.deepAssign( data, { id: 1, username: 'John Doe' } )
```