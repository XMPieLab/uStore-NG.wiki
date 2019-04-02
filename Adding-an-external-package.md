Adding an external package or library is done similarly to adding a package to any other React project. An external package/library can be, for example, one of the following: 

* React compliant library or framework
* JavaScript code wrapped with React
* JavaScript library that can be imported into a React project
* CSS only library 

Installation of an external package can be done with npm (the theme supports it by default). This is the recommended option to use. 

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

### Training video 

For a detailed example, watch the [Adding other React Components](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) video in the XMPie StoreFlow Training page of the Campus.