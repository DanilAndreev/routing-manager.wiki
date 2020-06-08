# changeRoute
```changeRoute()``` - function, used to rebuild and apply route.  
## Prototype
```changeRoute(params: object, [fromPath: string], [method: function]);```  
### Arguments  
* ___params___: object with information for route rebuild.
* ___fromPath___: current url, by default - ```window.location.pathname```.
* ___method___: function for applying new route, by default - __react-router-dom__ ```history.push```
