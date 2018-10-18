This page is used to help us research how to best convert our web application from Polymer to ReactJS. The goal is to have a parity match, but also to push it to the next level by improving where we previously failed.

## General recommendations

* Use ES Classes
* Manage types with [PropType](https://reactjs.org/docs/typechecking-with-proptypes.html)
* Manage state with [Redux](https://redux.js.org/basics/usagewithreact)

## Scaffolding

We need a tool to help us quickly setup our projects. We want to ensure we can create PWAs and when applicable building them as static websites. [React Starter Project](https://www.javascriptstuff.com/react-starter-projects/) lists **A LOT** of options.

Requirements:
* Create a PWA(PRPL pattern, Service worker, Shell app)
* Router
* State management (Redux)
* Webpack
  * Dev/prod environment
  * Pre-configured tests

Contenders:
* [React Static](https://react-static.js.org/docs/#quick-start) seems to be perfect for the task.
    * [Emotion](https://github.com/nozzle/react-static/tree/master/examples/emotion)
* [Next.js](https://nextjs.org/) is a very popular one and well documented.
    * [SW Precache](https://github.com/zeit/next.js/tree/canary/examples/with-sw-precache)
    * [Next Offline](https://github.com/hanford/next-offline)
* [React Boilerplate](https://github.com/react-boilerplate/react-boilerplate) Is the 4th most popular and apparently PWA enabled.
* [React PWA](https://github.com/Atyantik/react-pwa). At least the name is spot on!

### Lighthouse audits

| Name                  | Performance | PWA | Accessibility | Best Practices | SEO | Avg | Avg (no perf) |
|-----------------------|-------------|-----|---------------|----------------|-----|-----|---------------|
| react-pwa             | 70          | 23  | 100           | 93             | 100 | 77  | 79            |
| create-react-app (2.0)| 100         | 50  | 79            | 93             | 80  | 80  | 75            |
| nextjs                | 59          | 46  | 80            | 87             | 78  | 70  | 73 (77 w/ sw) |
| nextjs w/ sw-precache | 96          | 62  | 65            | 93             | 56  | 74  | 69            |
| react-static emotion  | 0           | 15  | 86            | 93             | 80  | 68  | 68            |
| react boiler-plate    | 1           | 19  | 72            | 93             | 90  | 55  | 55            |

`react-pwa` does everything well, except PWA... 😕 

`create-react-app` performs pretty well, but lacks a lot of functionalities an tends to lag behind with time as they aim for barebone react and stability.

So the next contender in line is `nextjs`. It scores pretty high, especially if we add the service worker. As a result, we are going to start with it and add the functionalities we need to reach a score >95 in each categories.
The "Building a Progressive Web App with Next.js" tutorial [part 1](https://able.bio/drenther/building-a-progressive-web-app-with-nextjs-part-i--00edasw) [part 2](https://able.bio/drenther/building-a-progressive-web-app-with-nextjs-part-ii--98ojk46) provides good information to help us achieve our goal.

Action items:
* Find a way to save the changes and be able to port them to any new application we would start with next.js.

## Styling

To manage CSS in react, it was recommend to use plain CSS. However some other options are available:

* [Emotion](https://emotion.sh) which allows to do CSS-in-JS which is very React-like

## Documentation

### General
* [Docsify](https://docsify.js.org/#/) is a very cool tool to generate documentation from Markdown without even a building step!

### Components

* [Storybook](https://storybook.js.org/) Seems to be a very popular alternative to Styleguidist. 
    * It even comes with a nice website to [learn it](https://www.learnstorybook.com/)!

## Testing

* [Jest](https://jestjs.io/) seems to be the preferred testing framework for React.
* [Enzyme](https://github.com/airbnb/enzyme) is a JavaScript Testing utility for React that makes it easier to assert, manipulate, and traverse your React Components' output.

### Coverage

* [Jest](https://jestjs.io/) has embedded support for coverage

## Component Libraries

We want to use component libraries using css-in-js for our own components. It would be nice to have a component library using the same technology (but not required).

Our main component libraries will be:

* https://ant.design/
* https://mobile.ant.design/

## List of components that we need to (re)create (_or find an alternative for_):

* Header
* Footer
* Localizer - The map with the marker return a location used to populate the list of nearby businesses.
  * Would probably be a good time to switch to MapBox
  * [React Mapbox GL](https://alex3165.github.io/react-mapbox-gl/)
* Nearby businesses list
* Email templatizer
* Email preview

## CI tasks:

Projects must implement the following CI tasks
* Formatter: [Prettier](https://prettier.io/)
* Linters
  * Code: [ESLint](https://eslint.org/)
  * Docs: [ESLint](https://eslint.org/)
* Static analyzers
  * [Deepscan](https://deepscan.io/home/)
* Documentation: 
  * Docsify
  * Storybook
* Unit test: [Jest](https://jestjs.io/)
* Coverage: [Jest](https://jestjs.io/)


## Resources

* [Awesome React](https://github.com/enaqx/awesome-react)
* [Next.js, Vs Gatsby Vs React-Static](https://medium.com/@tannerlinsley/%EF%B8%8F-introducing-react-static-a-progressive-static-site-framework-for-react-3470d2a51ebc)
* [Modernizr](https://modernizr.com/) to detect browser features in a clean way

## Discarded technologies

### Styling

* [PostCSS](https://postcss.org/)+[CSSNext](http://cssnext.io/) which allows to use future CSS syntax and so much more!

### Documentation

#### Components
* [Styleguidist](https://github.com/styleguidist/react-styleguidist) provides a great way to create a living style guide as well as documenting components

### Testing

#### Coverage

* [Istabul](https://istanbul.js.org/)


