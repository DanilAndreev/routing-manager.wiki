# Example project
## Table of contents
* [Task](#task)
* [Pages](#pages)
  * [index.js](#indexjs)
  * [InfoList.js](#infolistjs)
  * [InfoPanel.js](#infopaneljs)
  * [InputPanel.js](#inputpaneljs)
* [Try it](#try-it)
  * [Instruction](#instruction)
## Task
We will make simple demo page, which should display __input panel__ or __info panel__, according to route, and fill info by __id__.  
### Route structure
Lest think about route, it will look like:  
```/:id(/:panel)```  
___panel___ will be optional parameter.
## Pages
### index.js
```jsx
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
* __Panels__: this component contains __Switch__, inside which are stored __Routes__ with panels 
### InfoList.js
```jsx
import React from "react";
import {useChangeRoute} from "routing-manager";


const info = [
    "Hello, my name is John",
    "Hello darkness my old friend",
    "I am superstar"
]

function ListItem({text, id, ...props}) {
    const {changeRoute} = useChangeRoute();
    return (
        <li>
            <button onClick={event => changeRoute({id, panel: '(info)'})}> {text} </button>
        </li>
    );
}

export default function InfoList() {
    return (
        <div>
            <ul>
                {info.map((item, index) => <ListItem id={index.toString()} text={item}/>)}
            </ul>
        </div>
    );
}
```
* __InfoList__: this component contains list with buttons, created with ___info___ array.
* __ListItem__: list item with button. It has prop id and text. Route will be changed according to ___id___.  
Also, if no panel opened, button will open info panel.  
```event => changeRoute({id, panel: '(info)'})```  
### InfoPanel.js
```jsx
import React from "react";
import {useChangeRoute} from "routing-manager";


const info = [
    "Hello, my name is John",
    "Hello darkness my old friend",
    "I am superstar"
]

export default function InfoPanel() {
    const {getRouteParams, changeRoute} = useChangeRoute();
    const {id, panel} = getRouteParams();
    return(
        <div>
            <p>
                {info[id]}
            </p>
            <p>
                We are on panel: {panel} {id}
            </p>
            <button onClick={event => changeRoute({panel: 'input'})}> Go to input </button>
        </div>
    );
}
```
* __InfoPanel__: component will dispaly info according to ___id___, got from ```getRouteParams()```. Also this is a button, clicking on it will change panel to __input panel__.  
```event => changeRoute({panel: 'input'})```
### InputPanel.js
```jsx
import React from "react";
import {useChangeRoute} from "routing-manager";


export default function InputPanel() {
    const {changeRoute} = useChangeRoute();
    return(
        <div>
            <p>
                <input placeholder={'Input title'}/>
            </p>
            <p>
                <input placeholder={'Input text'}/>
            </p>
            <button onClick={event => changeRoute({panel: 'info'})} > Go to info </button>
        </div>
    );
}
```
* __InputPanel__: component will render some ```<input />``` components and button, which switches panel to __info panel__  
```event => changeRoute({panel: 'info'})```
## Try it
You can clone this 
[repository](https://github.com/DanilAndreev/routing-manager)
locally and try it by yourself.
### Instruction: 
1. clone repository with git: https://github.com/DanilAndreev/routing-manager.git
2. install [npm and Node.js](https://nodejs.org/en/download/)
3. open terminal in folder, which contains ___package.json___ file. (root of project)
4. run ```npm install``` command
5. run ```npm run start``` command


