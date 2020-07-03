# changeRoute
```changeRoute()``` - function, used to rebuild and apply route.  
## Prototype
```changeRoute(params: object, [fromPath: string], [method: function]);```  
> Optional parameters in brackets
### Arguments  
* ___params___: object with information for route rebuild.
* ___fromPath___: current url, by default - ```react-router-dom : location.pathname```.
* ___method___: function for applying new route, by default - __react-router-dom__ ```history.push```
### Building ___params___ object
Keys in json object must be identical to routeMask params.  
Each key can have 4 states: 
* __undefined__: do not change this route parameter.
* __null__: remove this parameter from route, use this with optional params.
* __'new parameter'__: replace this parameter with new value (will be converterd to string)
* __'(new parameter)'__: replace this parameter with new value if this parameter wasn`t declared in last route.
## Example
```jsx
import {
    ChangeRouteProvider, 
    useChangeRoute
} from "routing-manager";
import {BrowserRouter} from "react-router-dom";

function Component() {
    const {changeRotue} = useChangeRoute();
    return (
        <React.Fragment>
            <button onClick={() => useChangeRoute({id: 2, panel: 'options'})}>
                change id and open panel options
            </button>
            <button onClick={() => useChangeRoute({id: 1, panel: null})}>
                change id and close panel
            </button>            
            <button onClick={() => useChangeRoute({panel: null})}>
                close panel
            </button>
            <button onClick={() => useChangeRoute({id: 4, panel: '(settings)'})}>
                change id and open settings if any other panel isn`t open
            </button>
        </React.Fragment>
    );
}

function Providers() {
    return (
        <BrowserRouter>
            <ChangeRouteProvider routeMask={`/:id(/:panel)`}>
                <Component />
            </ChangeRouteProvider>
        </BrowserRouter>
    );
}
```