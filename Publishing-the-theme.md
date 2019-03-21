After theme development is finished, the next step is to create a theme package and upload it to the uStore server, so it will be available for assigning to a store. A theme can be assigned to multiple stores, then the theme can be customized for a specific store, using [Theme Customization](https://github.com/XMPieLab/uStore-NG/wiki/Theme-customization-overview) editor. See more about that in the Theme Customization section.

To create a theme package follow these steps:

1. Go back to the terminal and type:

   `Ctrl-C` (type y if needed to approve termination)

   `npm run publish -- name=<themeName> displayName='<displayName>'`

   Where the parameters are: 

   `themeName` is the unique identifier of the theme, there can be only one theme with this name on the server. The theme name can contain only letters, digits and underscore and its limited to 20 characters.

   `displayName` is the name to display in the back office when uploading the theme in theme management and assigning it to a store. The display name can be any string.

   The publish command will create a package with the given theme name, verify that no errors appear in the terminal. See the zip file with new theme name which is created next to the extracted folder, this is the theme package to upload.

   **NOTE**: use the publish command to pack a theme that is published for the first time. If the package you are working on is a custom theme that is already published on the server, and the required action is replacing this theme with the one you developed, use the republish command with no parameters:

   `npm run republish`

   The republish command will create a package with the same theme name, in order to perform a replace of existing theme. Notice that XMPie themes cannot be replaced, only custom themes uploaded by the customer.

2. Upload the theme package to backoffice – use New Theme button for creating a new theme, use Replace button for replacing an existing theme.

3. Go to store setup and connect theme to store, place store online.
4. Go to store preview -> store UI contains the new theme that you uploaded.
