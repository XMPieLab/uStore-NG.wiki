Adding an external package or library is similar to adding a package to any other React project. An external package/library can be, for example, one of the following: 

* React compliant library or framework
* JavaScript code wrapped with React
* JavaScript library that can be imported into a React project
* CSS only library 

Installation of an external package can be done with npm (the theme supports it by default). This is the recommended option to use. 

If npm refuses to install a package because of a peer dependency conflict on React, see [Packages that cap at React 18](#packages-that-cap-at-react-18) below.

Let's add a welcome notification which pops up when a user logs into the store. The suitable library for this is [react-toastify](https://github.com/fkhadra/react-toastify). Following the installation instructions, we’ll install the package using:

`npm install react-toastify`

The package should be installed without errors. 

Now let's add the code from the library documentation to the homepage. 
Open the **src/routes/Home.js** file and add an import statement to these files:

```javascript
import { ToastContainer, toast } from 'react-toastify';
import 'react-toastify/dist/ReactToastify.css';
```

In the same file, add into the `render` function the `ToastContainer` component:

```javascript
render () {
…
    return (
      	<Layout {...this.props} className="home">
        <ToastContainer />
        <div className="promotion-wrapper">
…
```

Add a function called `notify`. You may add additional settings as described in the documentation, such as position, autoClose, etc.

```javascript
notify = () => toast.info("Welcome to the online store", {
    position: toast.POSITION.TOP_CENTER,
    autoClose: 3000,
    hideProgressBar: true
  });
```

Then, in `componentDidMount` function add a call to the `notify` function:

```javascript
componentDidMount () {
…
    this.notify()
}
```

Take a look at your browser to see the result. When the homepage loads, the notification pops up at the top and disappears after 3 seconds:

![Homepage with notification](https://user-images.githubusercontent.com/12481103/55386130-7e2dbe00-5537-11e9-8ade-605318499dfe.png)

### Packages that cap at React 18

From uStore 26.3 the storefront runs on React 19. Some React libraries still declare a peer range ending at React 18 and will refuse to install next to it. Add an `overrides` entry so the package resolves to the project's pinned React:

```json
"overrides": {
  "some-react-18-package": { "react": "$react", "react-dom": "$react-dom" }
}
```

`$react` refers to the root `react` dependency, so the override never drifts from the pin when the theme is upgraded.

Do not install with `--legacy-peer-deps`. It only silences the warning while still permitting a nested React install — two React runtimes in one page, and every hook in the nested copy throws. It also has to be repeated on every machine and in CI, whereas `overrides` travels in `package.json`.

If a package genuinely breaks on React 19 rather than merely declaring an old peer range, it has to be replaced, not overridden.

### Training video 

For a detailed example, watch the [Adding other React Components](https://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=c716d2bb-cc07-41ed-a4d2-a7a1f86a9acc) video on XMPie Campus.
