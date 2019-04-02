Adding an external package or library is done similar to any other React project, it can be for example one of the following: 

* React compliant library or framework
* Javascript code wrapped with React
* Javascript library that can be imported to a React project
* CSS only library 

Installation of an external component can be done with npm (the theme supports it out of the box), and this is the recommended option to use. 

For example, we’d like to add a welcome notification popping up when a user login to the store. A library suitable for this need is [react-toastify](https://github.com/fkhadra/react-toastify). Following the installation instructions, we’ll install the component using:

`npm install react-toastify`

The component should be installed without errors. 

Then, we’ll add the code from the library documentation to the homepage. Open file **src/routes/Home.js** and add an import for the files:

```javascript
import { ToastContainer, toast } from 'react-toastify';
import 'react-toastify/dist/ReactToastify.css';
```

In the same file, add in the `render` function the `ToastContainer` component:

```javascript
render () {
…
    return (
      	<Layout {...this.props} className="home">
        <ToastContainer />
        <div className="promotion-wrapper">
…
```

Add a function called `notify` (with some options according to the documentation):

```javascript
notify = () => toast.info("Welcome to the online store", {
    position: toast.POSITION.TOP_CENTER,
    autoClose: 3000,
    hideProgressBar: true
  });
```

Then in `componentDidMount` add the call for the function:

```javascript
componentDidMount () {
…
    this.notify()
  }
```

See in browser the result - when the Homepage is first loading, the notification pops up at the top then disappears after 3 seconds:

![Homepage with notification](https://user-images.githubusercontent.com/7942533/55155495-29b5c780-5160-11e9-8dcd-6b39ab630b17.png)

### Training video 

For a fully demonstrated example, please go to [XMPie's campus](http://campus.xmpie.com) and watch the **'Adding other React Components'** video on the [uStore NG Themes](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) section in the XMPie StoreFlow Training page.