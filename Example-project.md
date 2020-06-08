# Example project
## Task
We will make simple demo page, which should display __input panel__ or __info panel__, according to route and fill info by __id__.  
### Route structure
Lest think about route, it will look like:  
```/:id(/:panel)```  
___panel___ will be optional parameter.
## Pages
### index.js
```
import React from "react";
import {ChangeRouteProvider} from "routing-manager";
import {Route, BrowserRouter as Router, Switch, useRouteMatch} from "react-router-dom";
import InfoPanel from "./InfoPanel";
import InputPanel from "./InputPanel";
import InfoList from "./InfoList";


function Panels() {
    const {path} = useRouteMatch();

    return (
        <Switch>
            <Route path={`${path}/info`}>
                <InfoPanel/>
            </Route>
            <Route path={`${path}/input`}>
                <InputPanel />
            </Route>
        </Switch>
    );
}

function Example() {
    return (
        <ChangeRouteProvider routeMask={`/:id(/:panel)`} startPath={'/1/info'}>
            <Switch>
                <Route path={`/:id`}>
                    <Panels/>
                </Route>
            </Switch>
            <InfoList />
        </ChangeRouteProvider>
    );
}

export default function ExampleRouter() {
    return (
        <Router>
            <Example/>
        </Router>
    );
}
```  
* __ExampleRouter__: this component contains __BrowserRouter__, imported as __Router__
* __Example__: this component contains __Switch__ with __Route__, inside which is stored __Panels__ component.  
This means, that component __Panels__ will be rendered just when route has id in structure, according to ___path___.
* __Panels__: this component contains __Switch__, nside which are stored __Routes__ with panels 