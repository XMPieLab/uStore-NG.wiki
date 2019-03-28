uStore theme is a localized application which supports all cultures that are available for the Storefront. The translation of texts in an NG store are either of dynamic text per store (e.g. category names, products names) or theme static text, which is identical in all themes. All out-of-the-box texts in the system are saved in the DB and retrieved from the server upon loading of the application.   

**Note:** When developing a localized theme, add all the required cultures to a test store in the Back Office, so you can select them in the Storefront and test the translated texts.  

### Add theme support for an out-of-the-box culture
It is possible to add new texts in the theme for newly developed areas. First you need to prepare the infrastructure for translating the text using the existing localization mechanism. After adding the support for text translation, the texts appear with the default “[no localization]” text, which denotes that the translation is not available yet. Once the text is translated and added to the theme, the correct translation appears according to the selected culture.  

Let’s look at this process using an example from the **ContactUs** page we’ve [ added previously](https://github.com/XMPieLab/uStore-NG/wiki/Adding-a-new-page).
1. Open the src\components\Layout\Header\index.js file and locate the link you’ve already added (CONTACT US). 
2. Change the CONTACT US text to:

```javascript
<div className="right-icons">
  <div style={{marginRight: '20px', width: '90px'}}>
    <Link to={urlGenerator.get({page:'contact-us'})}>
      <a>{t('Header.Contact_us')}</a>
    </Link>
  </div>
…
```

We’ve used the internal function t(), which gets as a parameter the localization key for the requested string to translate.  

3. Check in the browser that this text (in the English culture) has changed to `“[no localization]”`.  
4. Open the **src\localizations\en-US.json** file (this is the localization file for en-US) and add in the curly brackets the following line:

`{
    "Header.Contact_us":"Contact Us en-US"
}`

The localization file is constructed from a json object that has key-value pairs - a localization key and its translation. Repeat this for every localization file in each culture that the theme should support.  

**NOTE**: The localization key can hold any text legal in json, it is recommended to keep the notation of the prefix Page/Component name, then a dot and a unique identifier for the text.

5. Check in the browser that the text has changed to “Contact Us en-US”. 
Before publishing the theme, don’t forget that the correct translation should be supplied as the value of the key in this json object, and should be filled for all cultures relevant for this theme in the appropriate localization files. The localization files should be part of the theme so they can be published with the theme package.

### Add theme support for a custom culture
In case a theme should support a culture which is not one of uStore’s out-of-the-box cultures, it is possible to add the culture to the theme and then add customized localization keys and texts to the newly developed areas of the application.  

If there are no new texts, there is no need to add the culture to the theme at all, since the store administrator can add the translated texts to existing localization keys from the Back Office. The localization infrastructure of the theme then takes care of fetching the translations from the DB.  

When adding a new culture to a theme, you must make sure that the required culture is defined in the Back Office and assigned to the store.    

If the culture is not defined for the store, follow these steps:
1.	In uStore Back Office go to **Presets > Localizations**, click **New** and add the required culture. For example Bulgarian-Bulgaria. 
2.	In the **Cultures Sections** window, click **Resources** and click **Save** and **Back**. (You can also reach this window by clicking the **Translate** icon in the **Localization – Culture List** window.)
3.	Open your test store and then go to **Store Setup > Appearance** tab and add the culture.
4.	Click **Save** and **Place Online**.  

Now the culture is available in the store. When previewing the store (from the Back Office or in a development environment), you will see that the culture has been added to the Culture drop-down list located in the store’s header, and is available for selection. If you select the culture, you can see that the static text which has no translation shows the default `“[no localization]”` text.  

Add the culture to the theme: 
1.	Open the **src\components\Layout\Header\index.js** file and locate the link you’ve already added (CONTACT US). 
2.	Change the `CONTACT US` text to:
```javascript
<div className="right-icons">
  <div style={{marginRight: '20px', width: '90px'}}>
    <Link to={urlGenerator.get({page:'contact-us'})}>
      <a>{t('Header.Contact_us')}</a>
    </Link>
  </div>
…
```
We’ve used the internal function `t()`, which gets as a parameter the localization key for the requested string to translate.

3.	Create a json file under **src\localizations**, similar to the other culture files. The name of the file should be the culture code of this culture that can be found in the **Presets > Localization** window in the backoffice. In this example the file name should be **bg-BG.json**. Place the following lines in the file and save it:

`{
    "Header.Contact_us":"Contact Us bg-BG"
}`

4.	Open the **src\localizations\index.js** file and add a declaration for the new culture file as follows: 
```javascript
import enUs from './en-US'
import frFr from './fr-FR'
import deDE from './de-DE'
import jaJP from './ja-JP'
import enGB from './en-GB'
import esES from './es-ES'
import nlNL from './nl-NL'
import ptBR from './pt-BR'
import bgBG from './bg-BG'

…

const localizations = {
  'en-US' : i18n.create({ values: fixTranslationValues(enUs) }),
  'fr-FR' : i18n.create({ values: fixTranslationValues(frFr) }),
  'de-DE' : i18n.create({ values: fixTranslationValues(deDE) }),
  'ja-JP' : i18n.create({ values: fixTranslationValues(jaJP) }),
  'en-GB' : i18n.create({ values: fixTranslationValues(enGB) }),
  'es-ES' : i18n.create({ values: fixTranslationValues(esES) }),
  'nl-NL' : i18n.create({ values: fixTranslationValues(nlNL) }),
  'pt-BR' : i18n.create({ values: fixTranslationValues(ptBR) }),
  'bg-BG' : i18n.create({ values: fixTranslationValues(bgBG) })
}
```
5.	Check your browser to see whether when changing the language to Bulgarian, the text of the link in the header indeed changes to “Contact Us bg-BG”.   

Don’t forget, before publishing the theme, that the correct translation should be supplied as the value of the key in this json object in the **src\localizations\bg-BG.json** file. The localization files should be part of the theme in order to be published with the theme package.


### Training video 

For a fully demonstrated example, please go to [XMPie's campus](http://campus.xmpie.com) and watch the **'Localizing Theme text'** video on the [uStore NG Themes](http://campus.xmpie.com/e-LearningCourseDetails.aspx?id=b1bdbf95-4c61-468d-b907-2e87a51f78a1&mid=5c602f6c-c6a2-487e-ac55-be9b04bfcedf) section in the XMPie StoreFlow Training page.
