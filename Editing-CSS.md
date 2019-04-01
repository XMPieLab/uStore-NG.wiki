uStore NG comes with a theme editor that allows customization of common UI elements.  
To control the UI even further, you can use the Custom CSS tab within the theme editor.  


Here are a few common changes you might find useful:

**Replacing an SVG icons**  
To replace an svg icon, locate the parent element of the svg element and record its class, e.g. **.profile, .cart, .search, .back-block, .arrows**.  
Use the snippet below, and replace the first class in both rules (in this example **.cart**) with the the required area from the list above, for which you'd like to change the icon. For example for changing the cart icon:

```
.cart .icon-image {
   display: none;
}
.cart .icon-holder {
   background-image: url("../assets/<image-file>");
}
```
