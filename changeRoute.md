# changeRoute
```changeRoute()``` - function, used to rebuild and apply route.  
## Prototype
```changeRoute(params: object, [query: object], [fromPath: string], [method: function]);```  
> Optional parameters in brackets
### Arguments  
* ___params___: object with information for route rebuild.
* ___query___: object with information for query string rebuild.
* ___fromPath___: current url, by default - ```react-router-dom : location.pathname```.
* ___method___: function for applying new route, by default - __react-router-dom__ ```history.push```
### Building ___params___ object
Keys in json object must be identical to routeMask params.  
Each key can have 4 states: 
* __undefined__: do not change this route parameter.
* __null__: remove this parameter from route, use this with optional params.
* __'new parameter'__: replace this parameter with new value (will be converterd to string)
* __'(new parameter)'__: replace this parameter with new value if this parameter wasn`t declared in last route.
### Building ___query___ object
Each key can have 4 states: 
* __undefined__: do not change this query string parameter.
* __null__: remove this parameter from query string.
* __'new parameter'__: replace this parameter with new value.
## Example
#### Changing route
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
#### Changing query string
```jsx
import React from "react";
import {useChangeRoute} from "../components/ChangeRoute";


export default function InputPanel() {
    const {changeRoute, getQueryParams} = useChangeRoute();
    const {text, title} = getQueryParams();
    const [data, setData] = React.useState({});

    React.useEffect(() => {
        setData({text, title});
    }, []);

    function handleInput(event) {
        setData({...data, [event.target.name]: event.target.value});
    }

    return (
        <div>
            <button onClick={event => changeRoute({}, {title: null})}> Clear title </button>
            <button onClick={event => changeRoute({}, {text: null})}> Clear text </button>
            <p>
                <input
                    name={'title'}
                    placeholder={'Input title'}
                    onChange={handleInput}
                    value={data.title || ''}
                />
            </p>
            <p>
                <input
                    name={'text'}
                    placeholder={'Input text'}
                    onChange={handleInput}
                    value={data.text || ''}
                />
            </p>
            <button onClick={event => changeRoute({panel: 'info'}, data)}> Go to info</button>
        </div>
    );
}
```