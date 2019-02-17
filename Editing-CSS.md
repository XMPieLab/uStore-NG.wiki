uStore NG comes with a theme editor that allows customization of common UI elements.  
To control the UI even further, you can use the Custom CSS tab within the theme editor.  


Here are a few common changes you might find useful:

**Replacing an SVG icons**  
To replace an svg icon, locate the parent element of the svg element and record its class, e.g. .profile, .cart, .search, .back-block, .arrows.  
Use the snippet below. The class you recorded is referred as main-class in it.

```
.main-class .icon-image {
   display: none;
}
.main-class .icon-holder {
   background-image: url("../assets/<image-file>");
}
```

**Changing product image box height**