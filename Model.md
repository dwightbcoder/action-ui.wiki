# `class` Model

A proxied data model class with sync and change broadcasting

## Overview

```es6
class Model {
    constructor( Object data = {} ) {}
    Model clear() // Delete all data from the instance
    Model sync( Object data ) // Non-destructive sync of data object to the model
    Model watch( Function callback(Array changes) ) // Add a watch callback to listen to model data changes
    Model clearChanges() // Prevent current changes from propagating
}
```

## Usage

```es6
let model = new Model({
    success: false,
    data: { id: 1 }
})

model.watch(changes => console.info('model changed', changes))

model.sync({
    success: true,
    data: { id: 1, name: 'test' }
})
```

