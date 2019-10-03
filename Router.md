# `static` Router

A router singleton that routes page requests to controllers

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