# React component best practice
## 1. Basic Rules refer [esLintRules](http://eslint.org/docs/rules/)
* Only include one React component per file
* Always use JSX syntax
* Keep your components small (very small) – think of code reusability
* Use smart and dump components
* Use PropTypes
* Always bind the functions in the constructor method
* Do not use createElement unless you&#39;re initializing the app from a file that is not JSX
* Use Redux Containers to connect state to components

## 2. Mixins
Don't use mixins – refer [https://facebook.github.io/react/blog/2016/07/13/mixins-considered-harmful.html]

## 3. Naming

**Extensions** : Use Jsx or js extenstion for react component.
**Filename** : Use PascalCase for filenames. E.g., ReservationCard.jsx
**Reference Naming** : Use PascalCase for React components and camelCase for their instances
**Component Naming** : Use the filename as the component name. For example, ReservationCard.jsx should have a reference name of ReservationCard. However, for root components of a directory, use index.jsx as the filename and use the directory name as the component name
**Higher-order Component Naming** : Use a composite of the higher-order component&#39;s name and the passed-in component&#39;s name as the displayName on the generated component. For example, the higher-order component withFoo(), when passed a component Bar should produce a component with a displayName of withFoo(Bar).
**Props Naming** : Avoid using DOM component prop names for different purposes.

## 4. Declaration
Do not use displayName for naming components. Instead, name the component by reference.

## 5. Alignment
Follow proper alignment for your code refer esLint Rule.

## 6. Quotes
Always use double quotes (&quot;) for JSX attributes, but single quotes (&#39;) for all other JS.

## 7. Spacing
*Always include a single space in your self-closing tag.
*Do not pad JSX curly braces with spaces.

## 8. Props
*Always use camelCase for prop names.
*Omit the value of the prop when it is explicitly true.
*Always include an alt prop on &lt;img&gt; tags. If the image is presentational, alt can be an empty string or the &lt;img&gt;must have role=&quot;presentation&quot;.
*Do not use words like &quot;image&quot;, &quot;photo&quot;, or &quot;picture&quot; in &lt;img&gt; alt props.
*Use only valid, non-abstract ARIA roles.
*Avoid using an array index as key prop, prefer a unique ID.
*Always define explicit defaultProps for all non-required props.

## 9. Refs
Always use ref callbacks.

## 10. Parentheses
Wrap JSX tags in parentheses when they span more than one line.

## 11. Tags
*Always self-close tags that have no children.
*If your component has multi-line properties, close its tag on a new line.

## 12. Methods
*Use arrow functions to close over local variables.
*Bind event handlers for the render method in the constructor.
*Do not use underscore prefix for internal methods of a React component.
*Be sure to return a value in your render methods.

## 13. Ordering for class extends React.Component
1. Optional static methods
2. constructor
3. getChildContext
4. componentWillMount
5. componentDidMount
6. componentWillReceiveProps
7. shouldComponentUpdate
8. componentWillUpdate
9. componentDidUpdate
10. componentWillUnmount
11. clickHandlers or eventHandlers like onClickSubmit() or onChangeDescription()
12. getter methods for render like getSelectReason() or getFooterContent()
13. ptional render methods like renderNavigation() or renderProfilePicture()
14. render
