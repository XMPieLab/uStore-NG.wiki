After you've finished developing the theme, your next step is to create a theme package and upload it to the uStore server. After it is uploaded it can be assigned to a store. 

To create a theme package follow these steps:

1. Open the terminal and type:

   `Ctrl-C` (type y if needed to approve termination)

   `npm run publish -- name=<themeName> displayName='<displayName>'`

   Where the parameters are: 

   `themeName` - The unique identifier of the theme. There can be only one theme with this name on the server. The theme name can contain only letters, digits and underscore, and it is limited to 20 characters.

   `displayName` - The theme name displayed in the Back Office in Theme Management window, and in the Store Setup > Appearance tab, when assigning it to a store. The display name can be any string.

   The Publish command creates a package with the given theme name. Ensure there no errors in the terminal. A ZIP file with new theme name is created next to the root folder you've worked on to develop the theme. This is the theme package to upload.

   **NOTE**: If you've developed a new theme that hasn't yet been published on the server, use the Publish command to create the theme package. If you've developed a theme that has already been published on the server, and you wish to replace it with the one you've developed, use the Republish command with no parameters:

   `npm run republish`

   The RRRepublish command will create a package with the same theme name, in order to perform a replace of existing theme. Notice that XMPie themes cannot be replaced, only custom themes uploaded by the customer.

2. Upload the theme package to backoffice – use New Theme button for creating a new theme, use Replace button for replacing an existing theme.

3. Go to store setup and connect theme to store, place store online.
4. Go to store preview -> store UI contains the new theme that you uploaded.
