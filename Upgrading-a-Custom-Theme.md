When upgrading your uStore server to a new version, you can continue using your custom themes in your live stores since the new uStore versions are backward compatible. 
However, if you’d like to benefit from the version's latest features, enhancements and bug fixes, it is advisable to upgrade your custom themes to uStore's latest version.


The upgrade should be performed after the uStore server has been upgraded to the latest version. 
First, download the out-of-the-box theme from the uStore server, as described in [Getting Started > Setting up the environment](https://github.com/XMPieLab/uStore-NG/wiki/Getting-started#setting-up-the-environment), and extract it to a folder named **themeName_latest**.
Then, choose one of the following options:
1.	Update the latest version theme with the changes from your custom theme and create a new theme suitable for the latest version.

OR

2.	Use a file comparison tool (such as Beyond Compare) in order to compare the folder of the latest theme files with the folder of your own custom theme. Now just copy all the new files, sections and changes from the latest theme to your custom theme, without overriding your own changes. All folders should be copied except for: src/.next, node_modules, out, dist, and config.json file. Deleted files can also be deleted from your custom theme, unless used by your custom theme directly.

NOTE: if there are changes in the package.json file, please copy them as well and then run npm install on the theme project as described in Getting started-> [Setting up the environment](https://github.com/XMPieLab/uStore-NG/wiki/Getting-started#setting-up-the-environment) section.


After all changes are updated in the theme, you can check the updated theme in development environment. Open the updated theme folder in an IDE and continue as described in Getting started-> [Setting up the environment](https://github.com/XMPieLab/uStore-NG/wiki/Getting-started#setting-up-the-environment) section.
