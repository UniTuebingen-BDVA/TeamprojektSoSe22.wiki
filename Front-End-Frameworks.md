# Front-End Frameworks
A web framework is designed to make building websites, dynamic or static, significantly easier, by various methods, such as providing pre-built templates that can be edited, and partial reloads on dynamic websites to provide a smoother user experience. There exist both server-side and client-side web frameworks, but we will only delve into the latter, as the former is currently not relevant to our project. 
## Angular
Angular is a complete rewrite of AngularJS, developed by Google. Unlike its predecessor, it is based on TypeScript, not JavaScript, and uses a different internal logic, as well as providing dynamic loading, and sports a different syntax. 

Like most other frameworks, it is based on components, which are building blocks which can easily be rendered and changed based on user input. The HTML portion of any given component is called a template, which can accept any data, change it depending on directives, from their TypeScript Class, and render it, which can be dependent on optional CSS rules. With these, it is easy to reuse components to form a larger website. 

### Pro:
* Developed by Google -> unlikely that the support stops. But it’s irrelevant for us since we’re only writing a web app for this project and not for the next 10 years.
* Many templates
* Developed for using with TypeScript
* Tons of default functionalities => less coding required on our side

### Cons:
* Steepest learning curve

More information: [https://angular.io/guide/what-is-angular ](https://angular.io/guide/what-is-angular )
Code Example:
```
import { Component } from '@angular/core';

@Component({
  selector: 'hello-world',
  template: `
    <h2>Hello World</h2>
    <p>This is my first component!</p>
  `
})
export class HelloWorldComponent {
  // The code in this class drives the component's behavior.
}
```
## React
Developed by Meta/Facebook, React is primarily used to create user interfaces, though it can be purposed for many different needs instead.
Like Angular, it is made up of components, which have props (static data) which can be passed between them, and are usually defined as classes. Changing and rendering these to the DOM is the main purpose of React.  
What distinguishes it the most from Angular is its (optional) use of JSX, an extension of JavaScript, which can be used to write HTML much cleaner than 
It also uses a Virtual DOM, which significantly improves loading times. 

### General:
* Developed by Meta (formerly Facebook)
* declarative
* uses components for all functionality, that have props (static) and states (dynamic) information attached to them
* uses a XML-like language named JSX for functionality (adds significant complexity, especially for newcomers)

### Pros:
* Most used Framework -> Lots of  help on Stack Overflow

### Cons:
* Steep learning curve
* Bad Documentation

More information: [https://reactjs.org/docs/getting-started.html](https://reactjs.org/docs/getting-started.html)

### Code Example:
```
import React from 'react';
import './App.css';
  
function App() {
    return ( 
      <h1> Hello World! </h1>
    );
}
  
export default App;
```

## Vue
Vue was created by former developers from AngularJS (Angular’s precursor), and attempts to be more lightweight, deviating from it, focusing on the view layer specifically.

Just like the frameworks discussed above, Vue.js consists of reusable components, which can be used with data and functionality, and supports - like Angular(JS) - directives in the HTML elements themselves. 

Notable, Vue.js can be used in both their “Options API” or “Composition API” mode, with different, equivalent syntax, and supports JSX, and is thus adaptable based on the programmer’s previous experience. 

### General:
* based on certain aspects of AngularJS, but condensed and lightweight
* more focused on JS, works with TS too
* Two different styles, need to decide on one
* Options API (beginner friendly, better if you’re used to OOP)
* Composition API (less verbose, more flexible, more complex => better for larger projects)

### Pros:
* Best learning curve (easiest to get into)
* Syntax is based on JS and HTML
* Extremely lightweight (not a concern in this project, but useful beyond)

### Cons: 
* Smaller Community since it’s the most recent of the 3
* Only concerned with rendering the view layer (can be expanded with libraries) 

### Code Example:
```
<div id="app">
  {{ message }}
</div>

<script>
new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue.js!'
  }
})
</script>
```

More Information: [https://vuejs.org/guide/introduction.html#what-is-vue](https://vuejs.org/guide/introduction.html#what-is-vue)

## Vanilla TypeScript (no Framework)
* superset of JavaScript (=compiles into JS, and can thus be used alongside vanilla JS)
* Additional support for static types and OOP

### Pros:
* easier to get into
### Cons:
* lack of functionality compared to other frameworks

