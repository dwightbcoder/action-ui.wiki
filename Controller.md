# `class` Controller

Designed specifically to be used as a base class for controllers invoked `Router`

See the [Router](./Router) documentation for more information


## Overview

```es6
class Controller {
    constructor( View view )
}
```

## Usage

### Basic
```es6
let myController = new Controller( new View('controller') )
myController.helloWorld( 'Guest' ) // Manually trigger render to any `[ui-view="controller"]` element
```

### Recommended
```es6
class MyController extends Controller
{
    helloWorld(name)
    {
        this.view.render()
    }
}

Router.options = {
    controllers: { MyController: MyController }
}

Router.navigate( 'my/hello-world/guest'
```
