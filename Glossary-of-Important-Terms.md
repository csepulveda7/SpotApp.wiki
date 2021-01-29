## ReactJS Terms

**Single-Page Application**- an application that loads a single HTML page and all the necessary assets (such as JavaScript and CSS) required for the application to run. 

**[ES6](https://www.javascripttutorial.net/es6/)**-  refers to the most recent versions of the ECMAScript Language Specification standard, which the JavaScript language is an implementation of. 
* The ES6 version (also known as ES2015) includes many additions to the previous versions such as: 
    * arrow functions
    * classes 
    * template literals 
    * let and const statements. 

**[Babel](https://babeljs.io/docs/en/)**- the compiler most commonly used with React. Takes JavaScript code, transforms it, and returns JavaScript code in a different format. The most common use case is to take ES6 syntax and transform it into syntax that older browsers are capable of interpreting. 

**Package Managers**- Package managers are tools that allow you to manage dependencies in your project. 
* [npm](https://www.npmjs.com/) and Yarn are two package managers commonly used in React applications. 
* Both of them are clients for the same npm package registry.

**JSX**- a syntax extension to JavaScript. It is similar to a template language, but it has full power of JavaScript. 
* JSX gets compiled to React.createElement() calls which return plain JavaScript objects called “React elements”. 
* To get a basic introduction to JSX see the [docs](https://reactjs.org/docs/introducing-jsx.html) here and find a more in-depth tutorial on JSX [here](https://reactjs.org/docs/jsx-in-depth.html).

* React DOM uses camelCase property naming convention instead of HTML attribute names. For example, tabindex becomes tabIndex in JSX. The attribute class is also written as className since class is a reserved word in JavaScript:
```
const name = 'Clementine';
ReactDOM.render(
  <h1 className="hello">My name is {name}!</h1>,
  document.getElementById('root')
);
```
**[React elements](https://reactjs.org/docs/rendering-elements.html)**- the building blocks of React applications. Not to be confused with the more widely known concept of “components”. 
* An element describes what you want to see on the screen. 
* React elements are immutable.

**[Components](https://reactjs.org/docs/components-and-props.html)** - small, reusable pieces of code that return a React element to be rendered to the page.
* The simplest version of React component is a plain JavaScript function that returns a React element:
``` 
// Functional Component

function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
* Components can also be ES6 classes:
```
// Class Component

class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
* Components can be broken down into distinct pieces of functionality and used within other components.
* Components can return other components, arrays, strings, and numbers. 
* A good rule of thumb is that if a part of your UI is used several times (Button, Panel, Avatar), or is complex enough on its own (App, FeedStory, Comment), it is a good candidate to be a reusable component. 
* Component names should also always start with a capital letter (<Wrapper/> not <wrapper/>). 
* See [this](https://reactjs.org/docs/components-and-props.html#rendering-a-component) documentation for more information on rendering components.

**[props](https://reactjs.org/docs/components-and-props.html)**- are inputs to a React component. They are data passed down from a parent component to a child component.
* Remember that props are read-only. They should not be modified in any way:
```
function Welcome(props) {
  // Wrong!
  props.name = Cris;
}
```

* If you need to modify some value in response to user input or a network response, use **state** instead.

**props.children**-  available on every component. It contains the content between the opening and closing tags of a component. For example:
```
<Welcome> Hello world! </Welcome>
```
* The string `Hello world!` is available in `props.children` in the `Welcome` component:
```
function Welcome(props) {
  return <p>{props.children}</p>;
}
```
* For components defined as classes, use `this.props.children`:
```
class Welcome extends React.Component {
  render() {
    return <p>{this.props.children}</p>;
  }
}
```
**[state](https://reactjs.org/docs/state-and-lifecycle.html#adding-lifecycle-methods-to-a-class)**- A component needs `state` when some data associated with it changes over time. For example, a `Checkbox` component might need `isChecked` in its state, and a `NewsFeed `component might want to keep track of `fetchedPosts` in its state.

The most important difference between `state` and `props` is that `props` are passed from a parent component, but `state` is managed by the component itself.
* A component cannot change its `props`, but it can change its `state`.

For each particular piece of changing data, there should be just one component that “owns” it in its state.
* Don’t try to synchronize states of two different components. Instead, [lift it up](https://reactjs.org/docs/lifting-state-up.html) to their closest shared ancestor, and pass it down as props to both of them.

**[Lifecycle Methods](https://reactjs.org/docs/state-and-lifecycle.html#adding-lifecycle-methods-to-a-class)**- are custom functionality that gets executed during the different phases of a component. 
* There are methods available when the component gets created and inserted into the DOM ([mounting](https://reactjs.org/docs/react-component.html#mounting)), when the component updates, and when the component gets unmounted or removed from the DOM.

**[Keys](https://reactjs.org/docs/lists-and-keys.html)**- A “key” is a special string attribute you need to include when creating arrays of elements. 
* Help React identify which items have changed, are added, or are removed. 
* Should be given to the elements inside an array to give the elements a stable identity.
* Only need to be unique among sibling elements in the same array. They don’t need to be unique across the whole application or even a single component.

**[Refs](https://reactjs.org/docs/refs-and-the-dom.html)**- React supports a special attribute that you can attach to any component. 
* The ref attribute can be an object created by `React.createRef()` function or a callback function. 
* When the ref attribute is a callback function, the function receives the underlying DOM element or class instance (depending on the type of element) as its argument. 
* This allows you to have direct access to the DOM element or component instance.

**[Events](https://reactjs.org/docs/handling-events.html)**- Handling events with React elements has some syntactic differences:
* React event handlers are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.

**[Reconciliation](https://reactjs.org/docs/reconciliation.html)**- When a component’s props or state change, React decides whether an actual DOM update is necessary by comparing the newly returned element with the previously rendered one. 
* When they are not equal, React will update the DOM. This process is called “reconciliation”.

**Virtual DOM**- Another notable feature is the use of a virtual Document Object Model or virtual DOM. 
* React creates an in-memory data structure cache, computes the resulting differences, and then updates the browser's displayed DOM efficiently. 
* This allows the programmer to write code as if the entire page is rendered on each change, while the React libraries only render subcomponents that actually change.

**[Hooks](https://reactjs.org/docs/hooks-intro.html)**- a new addition to React v16.8 that let you use state and other React features without writing a class.
* Earlier, you could only use state by making a class component. You couldn’t use state in a functional component itself.
* Most used hooks are: [useState](https://reactjs.org/docs/hooks-state.html) and [useEffect](https://reactjs.org/docs/hooks-effect.html)
* Full Hooks API [here](https://reactjs.org/docs/hooks-reference.html)

**[Flux](https://react-redux.js.org/)**- architecture represents an alternative to the popular model-view-controller architecture. 
* Flux features actions that are sent through a central dispatcher to a store, and changes to the store are propagated back to the view. 
* When used with React, this propagation is accomplished through component properties.

**[Redux](https://react-redux.js.org/)** When creating a React application, it is likely that you will need to share state between components. 
* One way to do this is to pass the state into a child component as a prop, however, this gets messy quickly when introducing more states to pass and more layers of components.

## Web Development Terms
* [50 Web Dev Buzzwords](https://careerfoundry.com/en/blog/web-development/50-web-development-buzzwords-that-all-new-programmers-should-learn/)
* [Mozilla Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary)