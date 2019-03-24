##  Theme customization
A uStore NG store mode comes with a default theme, AquaBlue.
On a store by store level you can customize the theme to apply a specific branding to it, by changing logo, banner image, colors, font and more.  
The theme customization of one store does not affect the customization of another store, even if they share the same theme.  

## uStore NG HTML structure  
uStore 10 brings a new uStore NG store mode with a whole new homepage, category page, header and footer.  
These pages are working with a new frontend technology based on React.js.  
The rest of the pages, customization, cart, checkout and others have a header and footer in the new frontend technology, and an iFrame that shows the main content in the old ASP.net technology. More pages will be converted to the new technology in following versions.  
  
The HTML and CSS of the React.js technology is controlled by the theme.  
The CSS of the ASP.net content is controlled by the skin as you know it from previous versions of uStore. The skin files are embedded within the theme. read more in [[Theme file structure]].  
To make it easy to edit both the theme's and the skin's CSS, uStore introduces CSS variables that affect UI element throughout all the pages of uStore, and a CSS editor within the WYSIWYG theme editor.  

## Using the WYSIWYG theme editor  
uStore NG stores come with a WYSIWYG editor that allows customizing the look & feel within minutes.  
Unlike previous versions, you must not edit CSS directly in the file system of uStore.  
You can now do it all via the WYSIWYG theme editor.  
Read more about the theme editor in the [user guide](https://help.xmpie.com/uStore/v.10.0/Help/en/StoreSetup/Customizing_a_Theme.htm)  

## CSS variables
uStore NG comes with a set of CSS variables that affect various UI element throughout uStore.  
These variables include ability to change a font, logo, button color and corner radius, text color and more.  
Most of the CSS variables are controlled by the easy to use dials of the theme editor.  
The other few can be set in the Variables CSS section in the theme editor.  
Refer to [[Editing CSS variables]] for a full list of variables.  

## Editing CSS
With the theme editor you can now edit CSS easily.  
Just add the css classes you need in the Custom CSS section of the theme editor.  

## CSS Precedence
As you can see there are a few levels of theme customization.  
This is the CSS precedence of these edits, the higher level overrides the lower levels:
1. Custom CSS
2. Variables CSS
3. Changes in theme editor dials
4. Theme's default CSS

