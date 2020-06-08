# routing-manager
## Overview
routing-manager - is a library, based on 
[react-router-dom](https://reacttraining.com/react-router/web/guides/quick-start) 
and 
[route-parser](https://www.npmjs.com/package/route-parser), 
designed for managing complicated cyclic routes.
## Example
For example, you have route, looks like:  
```/:page(/:id)(/:tab)(/:panel)```  
> routes in brackets are optional.  

So, you need to change ___id___ from panel, and do not loose route data, which stands after ___id___.
This is what this library was made for. You just need to pass routeMask into ```ChangeRouteProvider``` and use ```changeRoute(options)``` to change route. 
Also, you can get route params according to routeMask using ```getRouteParams()```.

## Topics:
* [Getting started](/DanilAndreev/routing-manager/wiki/Getting-started)
* [Example project](/DanilAndreev/routing-manager/wiki/Example-project)
## Documentation
* [ChangeRouteProvider](/DanilAndreev/routing-manager/wiki/ChangeRouteProvider)
* [useChangeRoute](/DanilAndreev/routing-manager/wiki/useChangeRoute)
  * [changeRoute](/DanilAndreev/routing-manager/wiki/changeRoute)
  * [getRouteParams](/DanilAndreev/routing-manager/wiki/getRouteParams)