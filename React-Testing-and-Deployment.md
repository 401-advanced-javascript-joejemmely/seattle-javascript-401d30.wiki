## Testing React component

### Shallow Rendering

Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.

It's like unit testing for component

### Full Rendering

Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

It kind of emulates a browser.

### Static Rendering

Uses a library called Cheerio to generate HTML from the React component

### Jest Snapshot Testing

Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.

## Deploying a React application

To be compatible with the older browsers and to avoid using a development version of React in production, React application need a build step. When deploying, it is important to provide the right command `npm run build` or `yarn build`
