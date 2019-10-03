# `static` Router

A router singleton that routes page requests to controllers for **single page applications**

## Overview

```es6
void start() // Start routing (listen to navigation events and trigger navigate for the current pathname)
Promise navigate( String route, [Object data = {}] ) // Manually trigger a route navigation with optional data
String controllerName( String name ) // Convert a base controller name to Pascal-case so "default" becomes "DefaultController"
void onClick( Event e ) // Click event handler to intercept links (see options: `interceptLinks`)
void onPopState( Event e ) // PopState event handler to trigger navigation for browser back/forward and manage state
```

### Properties
```es6
static Object options // Global router options
```

### Options
* `controllers = {}` Collection of controllers to use for routing. If not specified `Controller` is used.
* `view = 'controller'` A `ViewFile` name or `View` object that will be targeted for routing events
* `state = {}` The current state object which will be stored and retrieved during navigation events
* `autoload = true` When enabled missing controller methods will be routed to the configured `autoloadMethod`
* `interceptLinks = true` When enabled clicks on links will automatically be intercepted and handled by `navigate()`
* `verbose = false` When set to true verbose console logging will be enabled
* `cssClass = { 'loading': 'loading', 'success': 'success', 'fail': 'fail' }`
* `pathSeparator = '/'` Change too "." to load views using a flat hierarchy
* `defaultController = 'default'` Default controller name used for implicit routes such as `"/index"` or `"/about"`
* `autoloadMethod = '__autoload'` Controller method to use for undefined methods when `autoload = true`
* `defaultMethod = 'index'` The default controller method to invoke, primarily for handling top-level route "/"
* `errorMethod = '__error'` The controller method to call in the case of a routing error
* `errorView = 'error'` The `ViewFile` name to load for error display
* `useControllerErrorViews = false` If enabled error views will be loaded for each controller sub-directory rather than only a root level error view

Options can be set directly such as `Router.options.verbose = true` or indirectly such as `Router.options = { verbose: true }`

## Usage

You will need your server to be configured to route all requests to your base file, typically `index.html`

For Apache you can use `.htaccess` provided below:

#### .htaccess
```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteRule ^index\.html$ - [L]
    RewriteCond %{REQUEST_URI} !(static|view)
    RewriteCond %{REQUEST_URI} !(\.view.html|\.hbs|\.css|\.js|\.png|\.jpg|\.gif|robots\.txt)$ [NC]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.html [L]
</IfModule>
```

### Basic

The default configuration can be used directly out of the box for a simple single-page website.

It will target view elements named `controller` and `ViewFile` to load external html views in the default locations of `view/{controller}/{method}.html`

```html
<div ui-view="controller"></div>
```

```es6
import { Router } from 'dist/es6/index.js'
Router.start()
```

Full examples are available via GitHub in the `example/` folder


### Advanced

For most web applications the Basic routing setup will be insufficient and you will want to provide custom controllers and use templated views.

You can take advantage of the included [Handlebars](http://handlebarsjs.com) powered [ViewHandlebars](./ViewHandlebars) and custom controllers

```es6
import { Router, Controller, ViewHandlebars } from 'dist/es6/index.js'

// Custom default controller
class DefaultController extends Controller
{
    index()
    {
        this.view.file = 'home' // Change view file
        this.view.render()
    }
}

// Configure router to use custom controller and ViewHandlebars
Router.options = {
    controllers: { DefaultController: Controller },
    view: new ViewHandlebars('controller')
}

// Start routing
Router.start()
```

### Controller file system structure

For organizational concerns it is recommended to store each controller in a separate `.js` within a `controller` folder and a module file to export them all together

```
controller/
    _module.js
    defaultController.js
    userController.js
```

#### _module.js
```es6
export * from './defaultController.js'
export * from './userController.js'
```

#### Import controller module collection
```es6
import { Router } from 'dist/es6/index.js'
import * as Controllers from './controller/_module.js'

Router.options.controllers = Controllers
Router.start()
```