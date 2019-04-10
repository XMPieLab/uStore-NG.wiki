The downloaded theme acts as a standard React application. This means that the layout of the UI can be modified inside the React components and pages, in the form of JSX. The JSX code, which will eventually be translated into HTML when rendering the component, is contained inside the JavaScript code of the React component. Look for the areas in the page or component that hold the rendering method or a return statement, and that is where you should modify/add code. [Learn more about JSX](https://reactjs.org/docs/introducing-jsx.html) 

Components of the application can be found in the **components** or **core-components** folders, whereas application pages can be found in the **routes** folder. Read more about these folders in [Theme file structure](https://github.com/XMPieLab/uStore-NG/wiki/Theme-file-structure). 

After starting the local node server for development using the npm start command (with the `server` parameter), use the [React extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) for developers tool (available for Chrome) to inspect the desired area of the application in order to determine where the specific code lies.

Let’s add a welcome message to the homepage that will appear at the top of the page under the header: 
![Homepage](https://user-images.githubusercontent.com/7942533/54876307-8474b980-4e16-11e9-82bc-896df047116c.png)

Using the React extension in the browser we can see the structure of the code:
![React Extension for Chrome](https://user-images.githubusercontent.com/7942533/54876309-8c345e00-4e16-11e9-8b37-f9a23a3effe2.png)

Inside the homepage resides the Layout Component. The Layout Component is a wrapper component that holds a header component, a main-content div and a footer component, and wraps all pages in the application. The main-content div holds the code of the Layout Component's children, which in this case are two divs - promotion-wrapper and middle-section. Let’s add our welcome message just before the promotion-wrapper div.

1. Navigate to _src\routes\Home.js_, and add the following `welcome-text` code inside the return statement:

```javascript
…
return (
      <Layout {...this.props} className="home">
        <div className="welcome-text">Welcome to the online store</div>
        <div className="promotion-wrapper">
…
```

2. Navigate to _src/routes/Home.scss_, and add the following `.welcome-text` class style inside the `.home` class:

```css
…
.home{
  .welcome-text{
    margin: 0 auto;
    width: 800px;
    font-size: 60px;
    color: skyblue;
  }
…
```
Check the browser to see that the text has been added to the homepage just before the promotion banner area:
![Homepage with welcome text](https://user-images.githubusercontent.com/7942533/54876532-424d7700-4e1a-11e9-9b89-a0330f09303f.png)


### Training video 

For a detailed example, please go to [XMPie's campus](http://campus.xmpie.com) and watch the **'Adding HTML content to a Theme page'** video on the [uStore NG Themes](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) section in the XMPie StoreFlow Training page.

For a detailed example, watch the [Adding HTML content to a Theme page](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) video (under **uStore NG Themes**) on the XMPie Campus.