# `static` Router

A router singleton that routes page requests to controllers

## Overview

```es6
void start() // Start routing (listen to navigation events and trigger navigate for the current pathname)
Promise navigate( String route, [Object data = {}] ) // Manually trigger a route navigation with optional data
void onClick( Event e ) // Click event handler to intercept links (see options: `interceptLinks`)
void onPopState( Event e ) // PopState event handler to trigger navigation for browser back/forward and manage state
```

### Options


## Usage