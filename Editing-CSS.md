uStore NG comes with a theme editor that enables customization of common UI elements.  
To further control the UI, you can use the "Custom CSS" panel within the theme editor.  


Here are a few common changes you might find useful:

**Replacing an SVG icons**  
To replace an svg icon, locate the required area of the svg element using developer tools in the browser and record the class of its parent element, e.g. **.profile, .cart, .search, .back-block, .arrows**.  
Use the snippet below, and replace the first class in both rules (in this example **.cart**) with the recorded class from the list above, for which you'd like to change the icon. 

For example for changing the cart icon:

```css
.cart .icon-image {
   display: none;
}
.cart .icon-holder {
   background-image: url("../assets/<image-file>");
}
```

For changing the user profile icon:

```css
.profile .icon-image {
   display: none;
}
.profile .icon-holder {
   background-image: url("../assets/<image-file>");
}
```
