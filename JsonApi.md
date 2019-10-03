# `class JsonApi` extends Model

Designed as a [JsonApi](https://jsonapi.org) data store with fetching and paging support. Currently **read-only** with `POST`/`PATCH`/`DELETE` planned for future releases.

## Overview

See parent class [Model](./Model) documentation for more information.

```es6
constructor( String baseUrl, Array|Object model ) {}
Model sync( Object json )
Promise fetch( String type [, var id] )
Promise page( String type [, int page = 1 [, int size = 0]] )
```

## Usage

Instantiate a new instance with the base API url and initial data (or `{}` if none is needed)

When data is fetched it will be cached within a new or existing Model instance keyed to the data type.

Any of these models can then be passed to a [View](./View) to listen and render the data when changed.

### Basic
```es6
let store = new JsonApi( 'https://api.myblog.com', {} )
store.fetch( 'posts', 5 ).then( model => console.info('posts[5]', model) )
store.page( 'posts', 1, 15 ).then( model => console.info('posts page #1', model) )
```

### Advanced

You pass in an array of data type keys as short-hand to automatically initialize their corresponding Model instance.

This will allow you to assign to a View to watch for changes immediately.

```es6
let store = new JsonApi( 'https://api.myblog.com', ['posts'] )
let view = new ViewHandlebars( 'posts' )
view.model = store.posts
store.fetch( 'posts', 1 ) // Will request the first post and trigger view render
```

## Paging

`JsonApi.page( type, page, size )` can be used to fetch an entire page of results.

```es6
let store = new JsonApi( 'https://api.myblog.com', ['posts'] )
let view = new ViewHandlebars( 'posts', 'posts-all', store.posts )
store.page( 'posts', 1, 10 ) // Will request the first page and trigger view render
```

The return Model data structure for a page request is as follows:

```js
{
    type: 'posts',
    number: 1,
    count: 9
    size: 10,
    model: { id: {type, id, attributes, relationships}, ... }, // Id = Model(response.data)
    links: {}, // See JsonApi spec
}
```

The 'posts-all' template `view/posts-all.hbs` may look like:
```hbs
<h1>Loaded Posts:</h1>
<ul>
    {{#each this}}
    <li><a href="/posts/show/{{id}}">{{attributes.title}}</a></li>
    {{/each}}
</ul>
```

Simply add the `[ui-view="posts"]` property to an element and it will be automatically updated any time additional records are fetched and cached:

```html
<div ui-view="posts"></div>
```


#### Pairing with Actions

The data store can be paired with a new Action to trigger loading JsonApi data store content:

```es6
let action = new Action( 'post-load', function( resolve, reject, data )
{
    store.fetch( 'posts', data.id )
         .then( () => resolve() )
         .catch( e => reject(e) )
}, store )
```

Because Actions automatically populate form data and data attributes you can then setup UI buttons that load specific content:

```html
<button ui-action="post-load" data-id="1">Load First Post</button>
<button ui-action="post-load" data-id="7">Load Post 7</button>
<button ui-action="post-load" data-id="29">Load Post 29</button>
```

Clicking any of those buttons will trigger fetching the corresponding record using the JsonApi store and update the corresponding view.