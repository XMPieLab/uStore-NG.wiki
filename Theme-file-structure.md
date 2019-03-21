After downloading a theme and extracting the theme package, the following file structure is presented under the root:

* **skin folder** – Files of uStore’s legacy skin, adapted to support the new uStore themes engine. These files and images are used in the uStore legacy pages, which are contained in an iframe inside the React application theme in most pages of the application. 

   Note that Custom skins prior to uStore version 10 are not supported. All skins must be recreated on top of the out-of-the-box skin files supplied with the theme, in order to maintain functionality of variables modified through the [Theme Customization](https://github.com/XMPieLab/uStore-NG/wiki/Theme-customization-overview) editor.

* **src folder** – The main source code folder for the React application. See more below.

* **config.json** – The config file of the theme which contains information regarding the theme. Don’t modify or remove this file.

* **thumbnail.png** – The theme’s thumbnail, which is displayed in the uStore Backoffice application when uploading the theme or when selecting it for a store. If the default thumbnail is replaced, the file name should be kept as is.

## src folder
This folder contains React components with layout and logic, style and asset files, which together control the UI of the new areas of the application. The src folder structure holds the entire React application and contains other areas that are either environment specific (React/Next.js) or uStore specific.

* **Environment-specific** – These files and folders should not be modified or removed.

   * Folders: .next, node_modules, npm_packages, out, pages.

   * All configuration files contained in the root folder. 

* **assets** – Holds the assets of the application, such as fonts and images. The initial images are the default ones used in the application.

* **components** – Contains most of the React code that describes the UI of the application. Its structure is hierarchal with sub folders that denote the application’s different areas (such as Header), and contain React components (.js files) and their matching style files (.scss files).

* **core-components** – Contains components which are common to the entire React application, and often repeated in more than one place. Their matching style files (.scss files) are also contained in the folder.

* **localization** – Contains the localization files for each of the out-of-the-box cultures provided with uStore installation. For more details on how to use and modify these files, see [localizations](https://github.com/XMPieLab/uStore-NG/wiki/Working-with-localization).

* **routes** – Contains React components which behave as pages in the application, i.e. they can be accessed through a specific route (URL) in the application.

* **services** – contains the theme service that initiate the custom state of the theme. It is possible to add custom services to this folder.

* **styles** – Contains style files.

* **ustore-internal** – Contains general [helper services](https://github.com/XMPieLab/uStore-NG/wiki/Helper-services) and specific behavior, which is internally used in the application. This folder and its content should not be modified or removed.

## Folder aliases in the theme
There are a few name aliases for folders in the theme: **$assets**, **$core-components**, **$themelocalization**, **$routes**, **$themeservices** (services folder), **$styles**, **$ustoreinternal**. By using them, we make sure that the folder is accessible in all working environments (development and production), and so the path to these folders should be constructed using these aliases. 

Examples for alias use:

In the _src\components\CategoryItem.js_ component, there is a reference to an image from the assets folder, using the alias **$assets** to assets folder:

```javascript
const imageUrl = model.ImageUrl ? model.ImageUrl : require('$assets/images/default.png')
```

In the _src\components\Layout\Header\Search.js_ component, the Icon component is imported from the core-component folder using the alias **$core-components** to core-components folder:

```javascript
import Icon from '$core-components/Icon'
```

In the _src\components\Layout\Header\Cart.js_ component, there is use of the urlGenerator util in order to construct a url for the link. The urlGenerator is imported from the ustore-internal folder using the alias **$ustoreinternal**:

```javascript
import urlGenerator from '$ustoreinternal/services/urlGenerator'
```