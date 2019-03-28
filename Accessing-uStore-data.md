As described in the [uStore library](https://github.com/XMPieLab/uStore-NG/wiki/uStore-library) page, you can access uStore data in the application. This data is referred to as the **state**. Redux is used for implementing the state management.

Let’s look at an example of a state: 
```javascript
{
	currentStore:'...', //Current store model  
	currentUser:'...', //Current user logged to the store  
	customState:'...', //Custom state of the application. It is populated from the application data and can be modified.  
	cultures:'...', //All cultures defined in the current store  
	currentCulture:'...', //Culture by which the UI is defined  
	currencies:'...', //Currencies defined in the current store  
        currentCurrency:'...', //Currency model by which the UI is displayed  
}
```

You can access all data models in the state by installing and opening the Redux DevTools in your browser:  

![redux chrome extension](https://user-images.githubusercontent.com/4184783/54881501-5fee0100-4e59-11e9-9f1f-8a2fdd59d889.png)

### Pages vs. Components
**Pages** and **components** are the application’s building blocks. 
A **page** contains multiple components, and it is the first HTML that is served from the server upon the initial load of the application. A **component** is a [React component](https://reactjs.org/docs/react-component.html) that defines UI and logic.   

The method of data retrieval differs between a page and a component.  

If you wish to access uStore data, you should first decide whether to access it from a page or from a component.  
If you wish to access data from a page (located under the routes folder), you will be able to access the data automatically, as follows:  

```javascript 
const { state: {currentStore, currentUser}} = this.props
```

If you wish to access the data from a **component**, you have two options. You can either pass props from the parent component, which may already have the data. However, if the required component is a child component located down the components tree, and you don’t want to pass the data through the entire tree, you can use the **withState** [HOC](https://reactjs.org/docs/higher-order-components.html).

### Example of state retrieval
In order to retrieve the state object inside the component:
* If component is [class component ](https://reactjs.org/docs/components-and-props.html) : 
```javascript 
const {state} = this.props
```

* If component is [functional component](https://reactjs.org/docs/components-and-props.html):
```javascript 
const Price = ({props, state}) => {}
```

All uStore data will be in the state object. For example:
```javascript 
const {currentStore, currentCurrency, currentCulture} = state
```

### Example of withState usage
1. Import the service:
```javascript 
import {withState} from '$ustoreinternal/services/withState'
```

2. Wrap the component export definition (e.g. the Price component):
```javascript 
export default withState(Price)
```

Full example:  

```javascript
import {withState} from '$ustoreinternal/services/withState'

const Price = ({state}) => {
  const {currentCurrency, currentCulture} = state
  
  return (
    <span>{currentCurrency.Code} - {currentCulture.Code}</span>
  )
}

export default withState(Price)
```

### Training video 

For a fully demonstrated example, please go to [XMPie's campus](http://campus.xmpie.com) and watch the **'Accessing uStore data'** video on the [uStore NG Themes](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) section in the XMPie StoreFlow Training page.