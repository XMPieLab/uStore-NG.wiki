## Backward compatibility
When you upgrade uStore to version 10, all existing stores are set to Legacy mode.  
This ensure full backward compatibility as your stores are still running on the legacy technology without any change.  
Custom skins, javascript added to stores and custom plugins will all work on legacy mode.

## Migrating a store to uStore NG  
Migration of a legacy store to a uStore NG mode requires the following actions:
1. Setting up the store to a uStore NG mode.
2. Customize the theme or create a new one, to resemble the previous skin
3. Test that javascripts added to the store still work well.
4. Test that custom plugins still work well. 

There is a good chance that javascripts and custom plugins will keep on working, as most of the uStore pages show the legacy ASP.net pages inside an iFrame, except for the homepage, category page, header and footer.  
Nevertheless, you should verify their operability.  

It is advisable to duplicate the live store, test all the changes on the duplicated store, and once ready, redo the changes on the live store.