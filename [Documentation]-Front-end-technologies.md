# Front-end technologies

## What is front-end?
Front-end is the term for the visual layer, which is used to refer to a model where the application logic layer is separated from the visual layer. The concept of front-end may define an abstraction layer, but this can be specified as a definition of an application that allows the user to communicate with a data-accessible and business logic layer, called back-end. This term is typically used in the field of web application design, which is based on technologies run in the user's browser. Modern front-end applications are applications built on the basis of HTML tag language, cascading CSS style sheets and interpreted JavaScript language using advanced libraries. The concept of front-end can also be associated with issues such as user interface design (UI Design) and user experience (UX Design).

## MPA vs SPA
MPA (Multi-Page Application) is a standard approach to creating websites, in which the server sends the user a built DOM tree with all the resources needed to render it. Each user action (form approval, moving to another subpage) involves reloading the page and resending the HTML document. Usually the server providing the HTML document also acts as the source of the application's business logic. So you can say that in this case the logic layer is not structurally separated from the presentation layer. 

SPA (Single-Page Application) is a relatively new approach to creating web applications. In this case, an HTML document is made available to the user only once and contains a JavaScript code that supports changes in the document's DOM tree. Any interaction with the user and the need to change content generates a change operation on only a portion of the DOM tree, so the page does not have to be reloaded. The SPA architecture requires the use of a data sharing server, because in this approach the visual sharing server does not store any business logic data.

The use of SPA architecture has a number of benefits, such as better user reception of the application, faster interaction, relieving the server (only fragments of data are updated, there is no need to render the whole page again). The disadvantage of this solution is the need to download relatively large files containing JavaScript code (this applies to the first loading of the page). On the other hand, modern browsers are increasingly better at handling this type of page, using caches. The SPA architecture is most often used in the case of utility applications (e.g. B2B), while MPA is used on websites where search engine optimization (SEO) is an important factor.

## Why not a desktop/mobile client?
While completing the task, one can wonder why it was not decided to build a desktop application, or a mobile application for Android, iOS. There are tools that would improve the release of applications for both systems (e.g. React Native, Xamarin). The problem is still the need to create an additional dextran application. Therefore, during the implementation of the project it was decided to create a web application that will be available regardless of the platform. The application displayed in the browser, adapted to mobile devices through the use of ready-made CSS frameworks, which allow for a simple implementation of mobile views. Another advantage of the web application is its availability and lack of need to install software. The problem here, however, may be a little bit worse feeling and smoothness when using the application, in comparison to the dextape version.

<div style="text-align:center;margin:30px 0;">
  <img width="220" src="https://i.imgur.com/W48h30E.png">
</div>


PWA (Progressive Web Apps) is a term used to describe a web application that appears to work like a native application. An application called PWA should be, among other things, network-independent, progressive, responsive and safe. In order to ensure these properties, service workers, local storage, push API, notifications API, reponsive web design are used.

## Available technologies
The aforementioned assumptions can be fulfilled by limiting themselves to JavaScript. Creating SPA applications without using libraries would be cumbersome and suboptimal. The community gathered around JavaScript is large, and the number of available libraries is constantly growing. JavaScript libraries are at the forefront of popular libraries among other technologies.

![](https://i.imgur.com/kRg2Wt8.png)

The most popular frontend technologies available for JavaScript are React, Angular and Vue. JQuery is also listed, while this technology is considered obsolete by the community. Although the number of other frameworks is large, we will limit ourselves to the best developed and most popular ones. An important element is also whether the technology is still developing. React, Angular and Vue are constantly being developed and a large community is gathered around them. The technology chosen should be as flexible and scalable as possible to allow for possible application development.

## Differences between technologies
The main technologies we will be comparing at this point will be React, Angular and Vue. The basic element distinguishing React from Angular and Vue is that it is only a library and not a fully-fledged framework. Angular provides comprehensive tools for building complex applications, while React is highly scalable through the ability to expand with dedicated libraries. Vue is characterized by the lowest input threshold and simplified structure, supports application building to a greater extent than determines its structure.

### React
- to be a fully-fledged framework requires additional libraries to be included;
- average entry threshold;
- uses a virtual DOM;
- allows you to build applications quickly with the Create React App;
- high popularity, over 70,000 threads on stackoverflow;
- well scalable;
- reusable components;

### Angular
- requires knowledge of TypeScript;
- high entry threshold;
- based on object-oriented programming;
- a lot of built-in components;
- possibility of building without using additional libraries;

### Vue
- requires basic knowledge of JS;
- low entry threshold;
- high flexibility;
- uses a virtual DOM similar to Reacta;
- small size;
- high performance;
- occasionally upgraded;
- the library is created by a small team;

React can be treated as a fully-fledged framework if considered in conjunction with the react-router, redux, etc. libraries. However, these things are not required for React to work, so the technology has high flexibility for integration with libraries or other tools. Natomiat Angulara is a framework that gives a good start to the creation of complex applications. To start using it properly you need to know TypeScript. Vue is one of the simplest frameworks in this list. It allows to keep the code clean, which is especially important for small teams and small projects. There are many answers to popular problems with using Vue, which makes the entry threshold relatively low. The frequency of React and Angular updates is high due to the fact that large teams are working on them, and both frameworks belong to IT giants.

## Which technique was chosen and why?
Considering all pros and cons, taking into account personal preferences and previous knowledge, React was chosen as the basis for building the front-end application. Considering the level of advancement of the team and the project, he seems to be the right choice.

## How the application was built
React version 16.12 was chosen as the base for creating the application. The project was built using Create React App tool. For dependencies management Yarn package manager was used, NPM can also be used without any problems.

![](https://i.imgur.com/50y0IBk.png)

### Project structure

```
app
├── package.json
├── public
│   ├── favicon.ico
│   └── ...
├── README.md
├── src
│   ├── actions
│   ├── api.js
│   ├── assets
│   │   ├── images
│   │   │   └── logo.png
│   │   └── scss
│   │       └── index.scss
│   ├── components
│   │   ├── main
│   │   │   └── App
│   │   │       ├── App.jsx
│   │   │       └── index.jsx
│   │   ├── modules
│   │   │   ├── Aside
│   │   │   │   ├── Aside.jsx
│   │   │   │   ├── index.jsx
│   │   │   │   └── Submenu
│   │   │   │       ├── index.jsx
│   │   │   │       └── Submenu.jsx
│   │   │   ├── GuestRoute
│   │   │   │   ├── GuestRoute.jsx
│   │   │   │   └── index.jsx
│   │   │   ├── ProtectedRoute
│   │   │   │   ├── index.jsx
│   │   │   │   └── ProtectedRoute.jsx
│   │   │   ├── Search
│   │   │   │   ├── index.jsx
│   │   │   │   └── Search.jsx
│   │   │   └── ...
│   │   ├── views
│   │   │   ├── Home
│   │   │   │   ├── Home.jsx
│   │   │   │   └── index.jsx
│   │   │   └── SignIn
│   │   │       ├── index.jsx
│   │   │       └── SignIn.jsx
│   │   └── ...
│   ├── config.js
│   ├── index.jsx
│   ├── reducers
│   │   ├── agencies.js
│   │   ├── index.js
│   │   └── session.js
│   ├── serviceWorker.js
│   └── store.js
└── yarn.lock
```
### Navigation after application
The `react-router-dom` library was used to navigate the application, which allows you to navigate between the created components depending on the URL given in your browser. Switching between subpages is done in JavaScript language, so there is no need to communicate with the server.

Below is a declaration of addresses where components will be available. In this case, the components act as subpages.
```javascript=
import {
  Route,
  Switch,
  BrowserRouter,
} from 'react-router-dom';

const App = () => (
    <BrowserRouter>
      <Header />
      <Switch>
        <Route exact path="/" component={Home} />
        <Route exact path="/employees" component={Employees} />
        <Route exact path="/agencies" component={Agencies} />
        // ...
      </Switch>
    </BrowserRouter>
);
```

### API queries
Queries to the server are made using the Axios library. Authentication is performed by attaching authentication data to the Axios query using Axios Interceptors.

### Application status management
The Redux and React Redux library was used to manage the status of the application. The `reducers` directory contains methods that support actions that modify the application state. Actions are invoked from the component level, while queries to the server are directed from the action level, which is possible to achieve with middleware. The Redux Thunk library allows you to make asynchronous API queries from the action level.

Example of action definition for downloading employee list:
```javascript=
const fetchUsers = () => async dispatch => {
  // Use dispatch using redux-thunk syntax
  dispatch({ type: 'FETCH_USERS_REQUEST' })

  try {
    const response = await axios.get('/api/users')
    const { data } = response

    dispatch({ type: 'FETCH_USERS_SUCCESS', data })
  } catch (error) {
    dispatch({ type: 'FETCH_USERS_FAILURE', error })
  }
}
```

### Atomic Design approach
We plan to use the Atomic Design approach to build the application structure. In this interface design system, the created components are divided into groups that correspond to the real-world structures. Interface elements are divided into the smallest structures, from which ever larger groups of elements are built. With this approach, the entire interface is built from previously prepared fragments. This allows for unification of application elements and multiple use of structures, while eliminating their duplication, which allows for easy introduction of changes in them.