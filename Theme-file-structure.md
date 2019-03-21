After downloading a theme and extracting the theme package, the following file structure is presented under the root:

* **skin folder** – Files of uStore’s legacy skin, adapted to support the new uStore themes engine. These files and images are used in the uStore legacy pages, which are contained in an iframe inside the React application theme in most pages of the application. 

Note: Custom skins prior to uStore version 10 are not supported. All skins must be recreated on top of the out-of-the-box skin files supplied with the theme, in order to maintain functionality of variables modified through the Theme Customization editor.

* **src folder** – The main source code folder for the React application. See more below.

* **config.json** – The config file of the theme which contains information regarding the theme. Don’t modify or remove this file.

* **thumbnail.png** – The theme’s thumbnail, which is displayed in the uStore Backoffice application when uploading the theme or when selecting it for a store. If the default thumbnail is replaced, the file name should be kept as is.
