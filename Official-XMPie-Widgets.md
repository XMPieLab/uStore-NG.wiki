# Official XMPie Widgets

Welcome to the official collection of widgets developed and maintained by XMPie for use with uStore. These widgets are designed to enhance the store experience for both administrators and end users, and are fully supported in production environments.

Widgets listed here are:
- Developed or approved by XMPie
- Compatible with current uStore versions
- Provided with documentation and SDKs for customization

---

## Adobe Express Widget

**Status**: Production-ready<!-- On-hold  -->  
**Compatible with**: uStore 26.2 and above  
**Purpose**: Enables customers to create or edit designs using Adobe Express directly from the store interface, in Easy Upload products.

<!-- ### Notice
As of November 25, 2025, the Adobe Express widget has been taken down, and it is being re-written to conform with Adobe's additional requirements.

This page will be updated once the new version is available. -->


![Alt](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/Adobe_Express_widget_in_storefront_500.png "Example of Adobe Express Widget in uStore storefront")


### Setup Instructions

1. **Download the Widget ZIP and upload to uStore**  
   - For details regarding installing widgets in uStore, see [widget management in uStore online help](https://help.xmpie.com/uStore/Latest/Help/en/Presets/Managing_Store_Widgets.htm)

2. **Enable in Store Theme**  
   - Go to `Customize Theme` for the relevant store  
   - Under `Widgets`, click `Add Widget`, select **Adobe Express** and assign it to the available slot

3. **Configure settings**  
   - The settings are in JSON format, and the full documentation is available below.
   - You should leave the "Adobe API key" field empty.

<!--and there are only two fields that the admin must fill:
      - "Adobe API key": Retrieve a free Adobe API key via https://developer.adobe.com/express/ , and make sure that the project name and the field "Public app name" in your approval request are identical.
      - "Adobe app name": Use the exact same value that you entered in the field "Public app name" in your approval request.
-->

### Downloads: 

* [Adobe Express Widget](https://raw.githubusercontent.com/XMPieLab/uStore-NG/master/widgets/AdobeExpress.zip) - upload to uStore Widget Preset to install and use.
* [Adobe Express SDK](https://raw.githubusercontent.com/XMPieLab/uStore-NG/master/widgets/AdobeExpress_sdk.zip) - download, unzip and refer to readme.md file to customize or develop.

### Developer Notes

- The widget supports customization of button labels and descriptions
- Only one slot is supported per store
- Mobile browsers are not supported due to Adobe Express limitations
- The widget uses the shopper's Adobe Express account for authentication

### Documentation

[Official Adobe Express uStore widget documentation, for store set up and for hiding in specific products](https://help.xmpie.com/uStore/Latest/Help/en/Presets/Setting_Up_Adobe_Express_Widget.htm).

---

## Coming Soon

- Custom HTML & CSS Widget *(Pending approval)*  
