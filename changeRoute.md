# changeRoute
```changeRoute()``` - function, used to rebuild and apply route.  
## Prototype
```changeRoute(params: object, [fromPath: string], [method: function]);```  
### Arguments  
* ___params___: object with information for route rebuild.
* ___fromPath___: current url, by default - ```window.location.pathname```.
* ___method___: function for applying new route, by default - __react-router-dom__ ```history.push```
### Building ___params___ object
Keys in json object must be identical to routeMask params.  
Each key can have 4 states: 
* __undefined__: do not change this route parameter.
* __null__: remove this parameter from route, use this with optional params.
* __'new parameter'__: replace this parameter with new value (will be converterd to string)
* __'(new parameter)'__: replace this parameter with new value if this parameter wasn`t declared in last route.