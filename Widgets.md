Widgets are pieces of code that can be added to specific locations in the uStore theme, to allow the storefront to support new functionality.

Previously, to enhance the functionality of the AquaBlue theme, you had to create a custom theme. For example, footer, promotional text or banner, could only be added by creating a custom theme. 

From uStore version 16.1, the AquaBlue theme comes with the option to add these features to designated areas of the storefront in the form of widgets. All you must do is connect a widget to a location and set its values.

Read more about managing widgets in the [uStore user guide](https://help.xmpie.com/uStore/Latest/Help/en/index.htm#t=Presets%2FManaging_Store_Widgets.htm). Or watch the widget video on [XMPe Campus](https://campus.xmpie.com/eLearning/xmpie-storeflow-training/installing-and-using-widgets).

# Beta widgets from XMPie

XMPie has created some sample widgets that provide commonly requested features to the storefront. The widgets below are free to download and use, but are currently beta versions and may change in future. If you encounter any problems, you should report them to XMPie Support, but fixes and improvements for beta widgets may be slower than for released products.

There is also a video on XMPie Campus showing the use and customization of the [beta sample widgets](https://campus.xmpie.com/eLearning/xmpie-storeflow-training/sample-widgets).

In addition to the widget download links below which can be uploaded to uStore, there are also a separate SDK links which include the project used to create the widget. To use the SDK, download and unzip the file and refer to the included readme.md file for more information.

## Custom HTML and CSS Widget

This widget allows you to inject any HTML and CSS into available widget slots. It is useful for adding text, links and images to the storefront. Common uses are to add details into the footer area, or to create notifications or banners. Note that any CSS added with widgets is applied only in the context of the widget - meaning that it will not apply to elements outside of the widget.

![Alt](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/HTMLandCSSWidgetsamples.jpg "Example use of the HTML and CSS Widget")

#### Downloads: 

* [Custom HTML and CSS Widget](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/CustomHTMLandCSS.zip) - upload to uStore Widget Preset to install and use.
* [Custom HTML and CSS SDK](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/CustomHTMLandCSS_SDK.zip) - download, unzip and refer to readme.md file to customize or develop.

## Homepage Banner Widget

The Homepage banner provides an alternative to the built-in homepage banner provided by the theme and includes a carousel function to support multiple images, text styling and three different animations. When using the Homepage Banner widget, you can simply hide the default banner image with this Custom CSS:

```css
.promotion-item {display:none;}
```

![Alt](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/HomePageBannerWidgetSample.jpg "Example use of the Homepage Banner Widget")

#### Downloads: 

* [Homepage Banner Widget](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/HomePageBanner.zip) - upload to uStore Widget Preset to install and use.
* [Homepage Banner SDK](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/HomePageBanner_sdk.zip) - download, unzip and refer to readme.md file to customize or develop.

## Featured Products Widget

This widget allows you to select a product group, or a list of separate products to display in a widget slot. The widget will pull product information and images and present them as boxes with adjustable look and feel. Clicking on any product will lead to the product’s page.

![Alt](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/FeaturedProductsWidgetSample.jpg "Example use of the Featured Products Widget")

#### Downloads: 

* [Featured Products Widget](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/FeaturedProducts.zip) - upload to uStore Widget Preset to install and use.
* [Featured Products SDK](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/FeaturedProducts_sdk.zip) - download, unzip and refer to readme.md file to customize or develop.

## Featured Widget

The featured widget can display a carousel of boxes that can display an image and text. Clicking a box can lead to any given URL. For example, it could link to a product page, product category page, or any external web page.

![Alt](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/FeaturedWidgetSample.jpg "Example use of the Featured Widget")

#### Downloads: 
* [Featured Widget](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/Featured.zip) - upload to uStore Widget Preset to install and use.
* [Featured SDK](https://raw.githubusercontent.com/XMPieLab/uStore-NG/refs/heads/master/widgets/Featured_sdk.zip) - download, unzip and refer to readme.md file to customize or develop.

# Developing custom widgets

In addition to the beta sample widgets provided above, you can purchase custom widgets from XMPie Professional Services or develop a widget that matches your exact requirements. You can then upload your widget to uStore, set the location (slot) on the storefront page where your widget will appear, and enter the required configuration.

uStore provides a sample text widget, which you can place in any slot and check its appearance.  

Note that the files below are to an SDK or project that is used to create a widget. Download the sample project, unzip the file and follow the instructions in the README.md file.

[Version 16 Widget sample application](https://downloads.xmpie.net/uStore/uStore16.1_SDK-D11EC3/widget_project_sample.zip)
<br/>
[Version 17.0+ Widget sample application](https://github.com/XMPieLab/uStore-NG/wiki/widget_project_sample_17.2.zip)
