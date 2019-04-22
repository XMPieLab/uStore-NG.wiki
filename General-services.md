As part of your theme development process, and in order to make development easier, you are given access to services that provided by uStore.  

All services are located under the **ustore-internal** folder. You should not make any changes to the content of this folder. Make sure to use the service without touching the code.

### Services 
**themeContext** – Exposes the theme’s current state:  
*   languageCode – Language code as shown in the URL (i.e. en-US).    
*   storeFriendlyID – Friendly ID of the current store.    
*   storeID – GUID of the current store.  
*   page – The current displayed page, i.e Home, Category, Cart.  
*   classicUrl – URL of uStore legacy store.  
*   securityToken - Token used for the API calls.  

**utils** – General utilities in the application:   
* getCookie - Get cookies from the browser.  
* deleteCookie – Delete cookies by name.  
* setCookie – Set cookies in the browser by key and value.  

**urlGenerator** – Enables to generate store URLs.   
You can use it in the <Link> tag in order to redirect to another page in the store.   

For example:
```javascript
<Link to={urlGenerator.get({page:'category', id:12})}>	
```
	
The **'get'** function of this service can receive two parameters: **'page'** (mandatory) and **'id'** (optional). The page parameter is the page name. The page name must be in kebab-case (i.e. _products-list_), as opposed to the page’s name in the routes folder, which uses Pascal case (i.e. _ProductsList_).  

The second parameter is the id of the page, and in this example it’s the category id.   
If you wish to get the id of the current page, do so by using the themeContext service:  
```javascript
contextService.getValue("id")
```

The following is the return value of the above example:
 ![image](https://user-images.githubusercontent.com/4184783/55060690-acfced80-507a-11e9-827c-45fa850d86e9.png)

