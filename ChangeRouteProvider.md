# ChangeRouteProvider
This povider must be placed after 
[react-router-dom](https://www.npmjs.com/package/react-router-dom) 
[```<BrowserRouter />```](https://reacttraining.com/react-router/web/api/BrowserRouter)
and before you will call ```useChangeRoute()``` hook.  
It provides you with routing-manager functional and contains routing templates, history and other data.
## Props
### ___startPath___
This prop used to determine start path for history. History is used to make ___fromPath___ not necessary parameter in ```changeRoute()```.
### ___routeMask___
Prop used to provide routing-manager with route structure, to allow parsing and smart replacing route parameters.  
You can use round brackets to determine optional parameters. Example:  
```/mypage/:id(/:panel)```
### ___other props___
Othre props passed directly to RoutingContext.Provider inside ChangeRouteProvider. See 
[React context](https://reactjs.org/docs/context.html)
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