# `class JsonApi` extends Model

Designed as a JsonApi data store with fetching and paging support. Currently **read-only** with `POST`/`PATCH`/`DELETE` planned for future releases.

## Overview

See parent class [Model](./Model) documentation for more information.

```es6
constructor( String baseUrl [, Array|Object model] ) {}
Model sync( Object json )
Promise fetch( String type [, var id] )
Promise page( String type [, int page = 1 [, int size = 0]] )
```

## Usage