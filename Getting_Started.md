# Getting Started

Action UI is a client-side library aimed at connecting functionality to a visual user interface simple and manageable. For example connecting a Form or Button to an API-backed action that reflects the request state in the UI automatically.

This guide is will help you quickly get setup and running in a new or existing project.


## Prerequisites

While Action UI has **no dependencies** it does heavily implements standard ES6 JavaScript [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) and [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

To get the most out of this library you will want to familiarize yourself with those aspects of modern JS.


## 1. Obtaining the library

ActionUI is designed to be used client-side in the browser either by simple drop-in of `action-ui.min.js` or using node via `npm install @dwightbcoder/action-ui`

Note that if you are using the bundle everything is packaged within the `ActionUI` root level object


## 2. Include Action UI

### Import using ES6
```es6
import * as ActionUI from './node_modules/@dwightbcoder/action-ui/dist/es6/index.js'
```

### Include the bundle directly in HTML

```html
<script src="./node_modules/@dwightbcoder/action-ui/dist/action-ui.min.js"></script>
```

It is recommended that you build your app within an es6 module file such as `app.js` and include it as a module within your `index.html` such as:

```html
<script type="module" src="app.js"></script>
```

### Example SPA app.js

```es6
import { Action, Router, ViewHandlebars as View } from 'dist/es6/index.js'
// Create your actions, controllers, models, and views here
Router.start()
```

(See examples for more information)

## 3. Profit

That's all there is to getting setup!

