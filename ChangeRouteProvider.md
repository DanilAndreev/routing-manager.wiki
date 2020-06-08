# ChangeRouteProvider
This povider must be placed after 
[react-router-dom](https://www.npmjs.com/package/react-router-dom) 
[```<BrowserRouter />```](https://reacttraining.com/react-router/web/api/BrowserRouter)
and before you will call ```useChangeRoute()``` hook.  
It provides you with routing-manager functional and contains routing templates, history and other data.
## Example
```
import {
    ChangeRouteProvider
} from "routing-manager";
import {
    BroswerHistory
} from "react-router-dom"


function App() {
    return(
        <BrowserRouter>
            <ChangeRouteProvider routeMask={'[your route mask]'}>
                <UserComponent />
            </ChangeRouteProvider>    
        </BrowserRouter>
    );
}

```