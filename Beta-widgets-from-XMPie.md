XMPie has created some sample widgets that add commonly requested features to the storefront. The widgets below are free to download and use, but are currently beta versions and may change in future. If you encounter any problems, you should report them to XMPie Support, but fixes and improvements for beta widgets may be slower than for released products.

The uStore help guide provides information on [how to add the widgets to your uStore server](https://help.xmpie.com/uStore/Latest/Help/en/Presets/Managing_Store_Widgets.htm). Once uploaded to your uStore server, you can apply and customize widgets on each store individually via the [theme editor](https://help.xmpie.com/uStore/Latest/Help/en/StoreSetup/Customizing_a_Theme.htm).

There is also a video on XMPie Campus that shows how to use and customize the [beta sample widgets](https://campus.xmpie.com/eLearning/xmpie-storeflow-training/sample-widgets).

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