# useChangeRoute
```useChangeRoute()``` - is a ReactJS hook, used to ```get changeRoute()```, ```getRouteParams()```, ```homePath``` from every component.  
Hook should be used in components, which stand after ```<ChangeRouteProvider />```  
### More info
Fro more information about ReactJS hooks see [react hooks](https://reactjs.org/docs/hooks-intro.html)  
## Example
```
function MyComponent() {
    const {changeRoute, getRouteParams, homePath} = useChangeRoute();
    return(
        ...
    );
}
```