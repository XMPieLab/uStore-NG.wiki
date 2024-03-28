## Functions

<dl>
<dt><a href="#getCurrentStore">getCurrentStore()</a> ⇒ <code><a href="#StoreModel">Promise.&lt;StoreModel&gt;</a></code></dt>
<dd><p>Gets the store to which the user is currently logged in. The store unique ID and the currently logged-in user are identified by the provided security token.</p>
</dd>
<dt><a href="#getCurrentUser">getCurrentUser()</a> ⇒ <code><a href="#UserModel">Promise.&lt;UserModel&gt;</a></code></dt>
<dd><p>Gets the currently logged-in user, who is identified by the provided security token.</p>
</dd>
<dt><a href="#updateUserPreferences">updateUserPreferences(value)</a> ⇒ <code>Promise.&lt;boolean&gt;</code></dt>
<dd><p>Update or create preferences for user that is currentlly logged-in to the store.</p>
</dd>
<dt><a href="#getCultures">getCultures()</a> ⇒ <code>Promise.&lt;Array.&lt;CultureModel&gt;&gt;</code></dt>
<dd><p>Gets the cultures of the store.</p>
</dd>
<dt><a href="#getCurrencies">getCurrencies()</a> ⇒ <code><a href="#CurrencyModelArray">Promise.&lt;CurrencyModelArray&gt;</a></code></dt>
<dd><p>Gets the currencies of the store.</p>
</dd>
<dt><a href="#getCartItemsCount">getCartItemsCount()</a> ⇒ <code><a href="#CartIndicatorModel">Promise.&lt;CartIndicatorModel&gt;</a></code></dt>
<dd><p>Gets the information about the cart items count.</p>
</dd>
<dt><a href="#renewToken">renewToken()</a> ⇒ <code><a href="#SecurityTokenModel">Promise.&lt;SecurityTokenModel&gt;</a></code></dt>
<dd><p>Renews the user session.</p>
</dd>
<dt><a href="#loginBySSOToken">loginBySSOToken(Token)</a> ⇒ <code><a href="#SecurityTokenModel">Promise.&lt;SecurityTokenModel&gt;</a></code></dt>
<dd><p>Logs the user into the store using temporary SSO token.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#CultureModelArray">CultureModelArray</a> : <code><a href="#CultureModel">Array.&lt;CultureModel&gt;</a></code></dt>
<dd><p>A list of the store&#39;s cultures</p>
</dd>
<dt><a href="#CurrencyModelArray">CurrencyModelArray</a> : <code><a href="#CurrencyModel">Array.&lt;CurrencyModel&gt;</a></code></dt>
<dd><p>A list of the store&#39;s currencies</p>
</dd>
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

<a name="getCurrentStore"></a>

## getCurrentStore() ⇒ [<code>Promise.&lt;StoreModel&gt;</code>](#StoreModel)
Gets the store to which the user is currently logged in. The store unique ID and the currently logged-in user are identified by the provided security token.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;StoreModel&gt;</code>](#StoreModel) - Returns information about a store to which the user currently logged in.  
<a name="getCurrentUser"></a>

## getCurrentUser() ⇒ [<code>Promise.&lt;UserModel&gt;</code>](#UserModel)
Gets the currently logged-in user, who is identified by the provided security token.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;UserModel&gt;</code>](#UserModel) - Returns information about a user that is currently logged-in to the store  
<a name="updateUserPreferences"></a>

## updateUserPreferences(value) ⇒ <code>Promise.&lt;boolean&gt;</code>
Update or create preferences for user that is currentlly logged-in to the store.

**Kind**: global function  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - Returns information about a user that is currently logged-in to the store.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | The string value. |

<a name="getCultures"></a>

## getCultures() ⇒ <code>Promise.&lt;Array.&lt;CultureModel&gt;&gt;</code>
Gets the cultures of the store.

**Kind**: global function  
**Returns**: <code>Promise.&lt;Array.&lt;CultureModel&gt;&gt;</code> - Returns a list of the store's cultures.  
<a name="getCurrencies"></a>

## getCurrencies() ⇒ [<code>Promise.&lt;CurrencyModelArray&gt;</code>](#CurrencyModelArray)
Gets the currencies of the store.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CurrencyModelArray&gt;</code>](#CurrencyModelArray) - Returns a list of the store's currencies.  
<a name="getCartItemsCount"></a>

## getCartItemsCount() ⇒ [<code>Promise.&lt;CartIndicatorModel&gt;</code>](#CartIndicatorModel)
Gets the information about the cart items count.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartIndicatorModel&gt;</code>](#CartIndicatorModel) - Returns the information about the cart items count.  
<a name="renewToken"></a>

## renewToken() ⇒ [<code>Promise.&lt;SecurityTokenModel&gt;</code>](#SecurityTokenModel)
Renews the user session.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;SecurityTokenModel&gt;</code>](#SecurityTokenModel) - Returns information about a security token.  
<a name="loginBySSOToken"></a>

## loginBySSOToken(Token) ⇒ [<code>Promise.&lt;SecurityTokenModel&gt;</code>](#SecurityTokenModel)
Logs the user into the store using temporary SSO token.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;SecurityTokenModel&gt;</code>](#SecurityTokenModel) - Returns information about a security token.  

| Param | Type | Description |
| --- | --- | --- |
| Token | <code>string</code> | The SSO token |

<a name="CultureModelArray"></a>

## CultureModelArray : [<code>Array.&lt;CultureModel&gt;</code>](#CultureModel)
A list of the store's cultures

**Kind**: global typedef  
<a name="CurrencyModelArray"></a>

## CurrencyModelArray : [<code>Array.&lt;CurrencyModel&gt;</code>](#CurrencyModel)
A list of the store's currencies

**Kind**: global typedef  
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

