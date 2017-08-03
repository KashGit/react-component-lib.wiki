# Adding new component to library  
## 1. Adding component
* Navigate to \react-component-lib-\src\components folder.
* Create new folder with same name as your component e.g. Nav.
* Create component .js, spec.js, index.js file e.g Nav.js, Nav.spec.js and index.js files.
* Add test cases specific to your component to spec.js file.
* Add component code to component .js file.
* Add export statement to index.js file.
`export  {Nav, NavIcon, NavText } from './Nav';`
* Execute test cases

## 2. Adding component example
* Navigate to \react-component-lib\src\docs\examples folder.
* Create new folder with same name as your component folder name in step 1.
* Create new .js file e.g. NavExample.js
* Add component example code, you can define multiple example for same component.

## 3. Adding component documentation
* Add proper comments to your component, RCL uses this comments to display information about components.
* Component level comments  
`/** Navigation Component to add navigation */
 export class Nav extends Component { }`



