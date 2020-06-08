# useChangeRoute
```useChangeRoute()``` - is a ReactJS hook, used to ```get changeRoute()```, ```getRouteParams()```, ```homePath``` from every component.  
Hook should be used in components, which stand after ```<ChangeRouteProvider />```  
## Example
```
function MyComponent() {
    const {changeRoute, getRouteParams, homePath} = useChangeRoute();
    return(
        ...
    );
}
```