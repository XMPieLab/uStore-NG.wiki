Adding a component to the theme is possible as in any other React project. You will need to add a .js file with the component code to the designated folder of the project. It is recommended that you add new components to the **src/components** folder, under the existing folder hierarchy. The new component can be either a [class component or functional component](https://reactjs.org/docs/components-and-props.html), choose the option that best suits your requirements.
You can also add styles to the component. It is recommended to place styles in a different .scss file which resides next to the component file. Import the styles into the component as explained for the ContactUs page component in [Adding a new page](https://github.com/XMPieLab/uStore-NG/wiki/Adding-a-new-page).   
 
### Passing Redux state to the component
Usually, a React component can get the relevant data from the state as props passed from the parent component. For encapsulation and easy reuse of the components, it is recommended to pass only data that is used inside the component and not the entire state. 

Having said that, sometimes there is a need to have the entire state or large parts of it available. For various reasons it may not be convenient to pass it from the parent, for example if the component is nested low in the component tree. In that case you can wrap the component with a HOC (Higher Order Component) called **withState**, which takes care of passing the entire state to the component. 
For example, open the Price component from **src/components/Layout/Price.js**. Note that the last row the export declaration is wrapped:
```javascript
export default withState(Price)
```

and the state is passed to the components as a property:
```javascript
const Price = ({model, state}) => {
…
```

The data inside the state can be parsed to objects and used in the component’s internal logic. In this example data has been parsed to show the current store, currency and culture, in order to display the price of a product in the correct formatting:

```javascript
const Price = ({model, state}) => {

const {currentStore, currentCurrency, currentCulture} = state
…
…
  let formatParams = {
      taxFormat: currentStore.TaxFormat,
      symbol: currentCurrency.Symbol,
      code: currentCurrency.Code,
      currencyFormat: currentCulture.CurrencyFormat,
      decimalSeparator: currentCulture.DecimalSeparator,
      decimalPlaces: currentCulture.DecimalPlaces
}
```

