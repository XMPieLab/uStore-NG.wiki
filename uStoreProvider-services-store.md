## Classes

<dl>
<dt><a href="#Store">Store</a></dt>
<dd><p>Represent the store logic and API in the system</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#StoreSeoConfigurationModel">StoreSeoConfigurationModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the SEO configuration of a store.</p>
</dd>
<dt><a href="#StoreModel">StoreModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a store.</p>
</dd>
<dt><a href="#UserRolesModel">UserRolesModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a user&#39;s role in a store.</p>
</dd>
<dt><a href="#UserGroupModel">UserGroupModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a user group.</p>
</dd>
<dt><a href="#CustomUserPropertyModel">CustomUserPropertyModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a custom user property.</p>
</dd>
<dt><a href="#UserModel">UserModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a user.</p>
</dd>
<dt><a href="#CultureModel">CultureModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a culture.</p>
</dd>
<dt><a href="#CurrencyModel">CurrencyModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a currency.</p>
</dd>
<dt><a href="#CartIndicatorModel">CartIndicatorModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the cart items count.</p>
</dd>
<dt><a href="#SecurityTokenModel">SecurityTokenModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a security token (a unique and non-guessable value) that is used for user authentication.</p>
</dd>
</dl>

<a name="Store"></a>

## Store
Represent the store logic and API in the system

**Kind**: global class  

* [Store](#Store)
    * [.loadCurrentStore()](#Store+loadCurrentStore) ⇒ [<code>StoreModel</code>](#StoreModel)
    * [.loadCurrentUser()](#Store+loadCurrentUser) ⇒ [<code>UserModel</code>](#UserModel)
    * [.loadStoreCultures()](#Store+loadStoreCultures) ⇒ [<code>Array.&lt;CultureModel&gt;</code>](#CultureModel)
    * [.loadStoreCurrencies()](#Store+loadStoreCurrencies) ⇒ [<code>Array.&lt;CurrencyModel&gt;</code>](#CurrencyModel)
    * [.loadCartItemsCount()](#Store+loadCartItemsCount) ⇒ [<code>CartIndicatorModel</code>](#CartIndicatorModel)
    * [.updateUserPreferences(preferences)](#Store+updateUserPreferences) ⇒ <code>Error</code> \| <code>boolean</code>

<a name="Store+loadCurrentStore"></a>

### store.loadCurrentStore() ⇒ [<code>StoreModel</code>](#StoreModel)
Set **state.currentStore** with the data of the store, that is associated with the security token and culture in the request headers.

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: [<code>StoreModel</code>](#StoreModel) - - the store data.  
<a name="Store+loadCurrentUser"></a>

### store.loadCurrentUser() ⇒ [<code>UserModel</code>](#UserModel)
Set **state.currentUser** with the user, that is logged-in to the store

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: [<code>UserModel</code>](#UserModel) - - the user data  
<a name="Store+loadStoreCultures"></a>

### store.loadStoreCultures() ⇒ [<code>Array.&lt;CultureModel&gt;</code>](#CultureModel)
Set **state.cultures** with the list of the cultures <a href="#CultureModel">CultureModel[]</a>, that are set for the store.

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: [<code>Array.&lt;CultureModel&gt;</code>](#CultureModel) - - list of the cultures  
<a name="Store+loadStoreCurrencies"></a>

### store.loadStoreCurrencies() ⇒ [<code>Array.&lt;CurrencyModel&gt;</code>](#CurrencyModel)
Set **state.currencies** with the list of the currencies <a href="#CurrencyModel">CurrencyModel[]</a>, that are set for the store.

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: [<code>Array.&lt;CurrencyModel&gt;</code>](#CurrencyModel) - - list of the currencies  
<a name="Store+loadCartItemsCount"></a>

### store.loadCartItemsCount() ⇒ [<code>CartIndicatorModel</code>](#CartIndicatorModel)
Get the cart items count.

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: [<code>CartIndicatorModel</code>](#CartIndicatorModel) - Returns the cart items count.  
<a name="Store+updateUserPreferences"></a>

### store.updateUserPreferences(preferences) ⇒ <code>Error</code> \| <code>boolean</code>
Set **state.currentUser.Preferences** with the user preferences

**Kind**: instance method of [<code>Store</code>](#Store)  
**Returns**: <code>Error</code> \| <code>boolean</code> - Returns information about a user that is currently logged-in to the store.  

| Param | Type | Description |
| --- | --- | --- |
| preferences | <code>object</code> | Preferences |

<a name="SeoTitleTagType"></a>

## SeoTitleTagType : <code>enum</code>
The types of title tags.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| NotIncluded | <code>number</code> | <code>1</code> | Do not add tag to titles of webpages. |
| Suffix | <code>number</code> | <code>2</code> | Add tag as the suffix to the webpage title. |
| Prefix | <code>number</code> | <code>3</code> | Add tag as the prefix to the webpage title. |

<a name="TaxFormatType"></a>

## TaxFormatType : <code>enum</code>
Defines whether the tax appears as part of the price.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| Exclude | <code>number</code> | <code>1</code> | Price does not include tax. |
| Include | <code>number</code> | <code>2</code> | Price includes tax. |
| Custom | <code>number</code> | <code>3</code> | Custom tax format built using the following placeholders: {Price}, {Tax} and {PriceIncludingTax}.<br/> E.g. "{Price} + {Tax} VAT = {PriceIncludingTax}" |

<a name="StoreType"></a>

## StoreType : <code>enum</code>
Store types.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| B2B | <code>number</code> | <code>1</code> | Business to business store. |
| B2C | <code>number</code> | <code>2</code> | Business to customer store. |
| uStoreConnect | <code>number</code> | <code>3</code> | In this store type uStore integrates with external e-commerce systems. |
| uStoreConnectEnterprise | <code>number</code> | <code>4</code> | In this store type uStore integrates with external e-commerce systems with extended functionality. |

<a name="GenderType"></a>

## GenderType : <code>enum</code>
Gender options.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| Male | <code>number</code> | <code>1</code> | Male. |
| Female | <code>number</code> | <code>2</code> | Female. |

<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
<a name="StoreSeoConfigurationModel"></a>

## StoreSeoConfigurationModel : <code>Object</code>
Provides information about the SEO configuration of a store.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| TitleTag | <code>string</code> | The tag that is added to the titles of all webpages of the store. |
| TitleTagType | [<code>SeoTitleTagType</code>](#SeoTitleTagType) | The type of title tag. |
| Title | <code>string</code> | The title of a webpage. |
| Description | <code>string</code> | The description of a webpage. |

<a name="StoreModel"></a>

## StoreModel : <code>Object</code>
Provides information about a store.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the store. |
| FriendlyID | <code>number</code> | The friendly ID of the store. |
| Name | <code>string</code> | The name of the store. |
| Description | <code>string</code> | The description of the store. |
| ExternalID | <code>string</code> | The ID of the store in an external application. |
| PrimaryCurrencyID | [<code>GUID</code>](#GUID) | The unique ID of the primary currency in the store. The billing will always be performed using the primary currency. Secondary currencies are used for display only. |
| ShowCurrencyCode | <code>boolean</code> | Determines whether to show currency abbreviation. |
| RequireOrderApproval | <code>boolean</code> | Indicates if orders in the store should be approved prior to submission. |
| TaxFormatType | [<code>TaxFormatType</code>](#TaxFormatType) | Defines whether the tax appears as part of the price in the store products. |
| TaxFormat | <code>string</code> | The tax display format built using the following placeholders: {Price}, {Tax} and {PriceIncludingTax}. |
| SeoConfiguration | [<code>StoreSeoConfigurationModel</code>](#StoreSeoConfigurationModel) | The SEO configuration of the store. |
| StoreType | [<code>StoreType</code>](#StoreType) | The store type. |

<a name="UserRolesModel"></a>

## UserRolesModel : <code>Object</code>
Provides information about a user's role in a store.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Shopper | <code>boolean</code> | Indicates if the user has permission to purchase products in the store. |
| Approver | <code>boolean</code> | Indicated whether the user has permissions to approve or disapprove purchases in the store. |

<a name="UserGroupModel"></a>

## UserGroupModel : <code>Object</code>
Provides information about a user group.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | The name of the user group. |

<a name="CustomUserPropertyModel"></a>

## CustomUserPropertyModel : <code>Object</code>
Provides information about a custom user property.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | <code>number</code> | The ID of the custom user property. |
| Name | <code>string</code> | The name of the custom user property. |
| Value | <code>string</code> | The value of the custom user property. |

<a name="UserModel"></a>

## UserModel : <code>Object</code>
Provides information about a user.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the user. |
| FriendlyID | <code>number</code> | The friendly ID of the user. |
| FirstName | <code>string</code> | The user's first name. |
| LastName | <code>string</code> | The user's last name. |
| Email | <code>string</code> | The user's email address. |
| ExternalID | <code>string</code> | The ID of the user in an external application. |
| Roles | [<code>UserRolesModel</code>](#UserRolesModel) | The user's role(s) in the store. |
| Groups | [<code>Array.&lt;UserGroupModel&gt;</code>](#UserGroupModel) | The list of user groups to which the user belongs. |
| PhoneNumber | <code>string</code> | The user's phone number. |
| MobileNumber | <code>string</code> | The user's mobile number. |
| FaxNumber | <code>string</code> | The user's fax number. |
| CompanyName | <code>string</code> | The user's company name. |
| Department | <code>string</code> | The user's department. |
| JobTitle | <code>string</code> | The user's job title. |
| Gender | [<code>GenderType</code>](#GenderType) | The user's gender. |
| Birthday | <code>Date</code> | The user's birthday. |
| CustomProperties | [<code>Array.&lt;CustomUserPropertyModel&gt;</code>](#CustomUserPropertyModel) | The user's custom properties. |
| IsAnonymous | <code>boolean</code> | Indicates whether the user is anonymous. |
| Preferences | <code>string</code> | User's preferences for UI based on the store. |

<a name="CultureModel"></a>

## CultureModel : <code>Object</code>
Provides information about a culture.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the culture. |
| FriendlyID | <code>number</code> | The friendly ID of the culture. |
| Name | <code>string</code> | The name of the culture as written in the culture's language (e.g. "Español"). |
| LanguageCode | <code>string</code> | The language code according to the ISO 3166-1 standard (e.g. "en-US"). |
| CountryCode | <code>string</code> | The country code according to the ISO 3166-1 standard (e.g. "US"). |
| CurrencyFormat | <code>string</code> | The currency display format built using the following placeholders:                                   {Amount} and {Symbol}.                                   E.g.: "{Symbol}{Amount}" will be shown as $100                                         "{Amount}{Symbol}" will be shown as 100$ |
| DecimalSeparator | <code>string</code> | The character used as the decimal separator in the prices. Usually it is a comma or a period. |
| DecimalPlaces | <code>number</code> | The number of decimal places in the price after the decimal separator.                                     E.g.: $2.50 will be shown if the value is 2 and $2.5 will be shown if the value is 1. |

<a name="CurrencyModel"></a>

## CurrencyModel : <code>Object</code>
Provides information about a currency.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the currency. |
| FriendlyID | <code>number</code> | The friendly ID of the currency. |
| Name | <code>string</code> | The name of the currency. |
| Symbol | <code>string</code> | The symbol of the currency. |
| Code | <code>string</code> | The currency code according to the ISO 4217 standard (e.g. "USD"). |
| ConversionRate | <code>number</code> | The conversion rate from the store's primary currency to this currency. E.g. If the primary currency is USD, this currency is EUR and the conversion rate is 0.886285, then 1 USD = 0.886285 EUR. |

<a name="CartIndicatorModel"></a>

## CartIndicatorModel : <code>Object</code>
Provides information about the cart items count.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ItemsCount | <code>number</code> | The total number of items in the cart. |

<a name="SecurityTokenModel"></a>

## SecurityTokenModel : <code>Object</code>
Provides information about a security token (a unique and non-guessable value) that is used for user authentication.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Token | <code>string</code> | The security token. |

