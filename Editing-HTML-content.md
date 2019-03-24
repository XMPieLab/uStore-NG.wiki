The downloaded theme acts as a regular React application, thus the layout of the UI can be modified inside the React components and pages, in the form of JSX. The JSX code, which will eventually be translated into HTML when rendering the component, is contained inside the JavaScript code of the React component. Look for the areas in the page or component that hold the rendering method or a return statement, and that is where you should modify/add code. [Learn more about JSX](https://reactjs.org/docs/introducing-jsx.html) 

Components of the application can be found in the **components** or **core-components** folders, application pages can be found in the **routes** folder. Read more about these folders in [Theme file structure](https://github.com/XMPieLab/uStore-NG/wiki/Theme-file-structure) 

After starting the local node server for development using the npm start command (with the `server` parameter), use the [React extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) for developers tool (available for Chrome) in order to inspect the desired area of the application to determine where the specific code lies.

Let’s add welcome text to the Homepage that will appear at the top of the page under the Header: 



## Training video 

The following Campus video demonstrates how to make basic HTML changes to the uStore NG AquaBlue Theme:

[![Campus video](https://github.com/XMPieLab/uStore-NG/blob/master/video-thumbs/4-add-html.jpg)]( http://campus.xmpie.com/DocVideo.aspx?id=121342b7-716d-43a5-9ef2-5d51166ca1d7&auth=071249040113229226192067015074003114056238075169)