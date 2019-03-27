## Making sure the data in the Redux state is ready  
The population of the Redux state upon the first loading of the application happens a-synchronously, so occasionally when accessing data from the state or the custom state, the data is not available yet, and the component rendering may fail. Note that while developing the theme it can work properly; however, when publishing the theme it may fail on the production environment. Therefore, it is important to write safer code and make sure the data already exists in the state and is ready for use.   

For example, if adding a welcome message with the name of the current user, you can add the following code to the Homepage:
```javascript
…
return (
      <Layout {...this.props} className="home">
        <div className="welcome-text">
          {currentUser && currentUser.FirstName}, welcome to the online store
        </div>
        <div className="promotion-wrapper">
…
```
Notice that existence of the currentUser in the state is being verified before accessing it’s FirstName property.  



## Using urlGenerator in a component
The urlGenerator service helps to construct the internal application URL for the requested page. This service accesses the Redux state in order to know the current culture of the application. Therefore, if you add a code that requires using the urlGenerator, always place this code inside the component code and not outside, so that the data in the state will be available for the urlGenerator when needed.

## withRouter
It is occasionally needed to extract information from the URL of the application, such as query params, current page, etc. The components and pages in the theme can use the [withRouter](https://github.com/zeit/next.js/#using-a-higher-order-component) HOC from next/Router, which makes the router object available in the component scope via its props. See the use of this HOC in the **src\components\Layout\Header\Search.js** component, when the router from the props is used for getting the relative URL (asPath parameter) and extracting the search term from the query params:  
```javascript
…
setSearchValue() {
    const {router: {asPath, query}} = this.props
    const searchValue = asPath.indexOf('/search/') > -1 ? query.id : ''
    this.setState({searchValue})
  }
…

export default withRouter(withState(Search))
```

**Notice** that this component is also uses the withState HOC explained in the [accessing uStore data](https://github.com/XMPieLab/uStore-NG/wiki/Accessing-uStore-data) section.

## Line ellipsis
When developing new sections in the application, new text is often added. The text may be longer than its designated space in the UI. In this case, it is possible to limit the text length so that it will appear cut and show 3 dots at the end denoting that the full text is not shown ([ellipsis](https://en.wikipedia.org/wiki/Ellipsis)). 
To limit the text of a single line, simply add the className truncate to the element containing the text. 
Example for the use of this class can be seen in the **src\components\Layout\Header\SignOut.js** component:
```javascript
…
return (
    <div className="signout">
      <div className="info">
        <div className="title">{t('Profile.My_Account')}</div>
        <div className="greeting truncate">{t('SignOut.Hello_Message', {FirstName})}</div>
      </div>
      …
    </div>
  )
…

```
If the user’s first name is too long, it will truncate:

![Line ellipsis in user first name](https://user-images.githubusercontent.com/7942533/55061666-f6e6d300-507c-11e9-9583-b2894c256e59.png)
