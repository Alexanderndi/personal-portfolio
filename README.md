# Personal Portfolio Website in React

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).


Built using:

- Front-end library: React
- CSS framework: React-bootstrap
- CSS animations library: Animate.css

Use Node.js 20.19+ on the 20.x line or Node.js 22.12+ and run `npm ci` from the project root.

The `react-scripts` overrides pin `domutils` to a patched release for
[CVE-2026-145165](https://github.com/advisories/GHSA-42h4-gpjh-8xhf).
RenderKid needs a compatible selector and parser because `domutils` 4 removed
the `isTag` export. The SVG optimizers supply their own selector adapters.
Recheck these overrides when upgrading the build tools with `npm ls domutils`.

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.
