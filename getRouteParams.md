# getRouteParams
```getRouteParams()``` - function, used to get route parameters.
## Prototype 
```getRouteParams([url: string])```  
> Optional parameters in brackets
### Arguments
* ___url___: current url to parse. Be default - ```window.location.pathname```  
## Example  
```jsx
import {
    ChangeRouteProvider, 
    useChangeRoute
} from "routing-manager";
import {BrowserRouter} from "react-router-dom";

function Component() {
    const {getRouteParams} = useChangeRoute();
    const {panel} = getRouteParams();
    return (
        <p>
            We are on panel: {panel || 'panel not set'}
        </p>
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