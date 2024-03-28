## Classes

<dl>
<dt><a href="#Culture">Culture</a></dt>
<dd><p>Represents the culture logic in the system</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#CurrencyModel">CurrencyModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a currency.</p>
</dd>
<dt><a href="#ProductPriceModel">ProductPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s price and tax.</p>
</dd>
<dt><a href="#PriceModel">PriceModel</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="Culture"></a>

## Culture
Represents the culture logic in the system

**Kind**: global class  

* [Culture](#Culture)
    * [.setCurrentCurrency(currentCurrency)](#Culture+setCurrentCurrency)
    * [.setCurrentCultureByLanguage(languageCode)](#Culture+setCurrentCultureByLanguage)
    * [.getConvertedPrices(priceModel)](#Culture+getConvertedPrices) ⇒ [<code>PriceModel</code>](#PriceModel)

<a name="Culture+setCurrentCurrency"></a>

### culture.setCurrentCurrency(currentCurrency)
Set **state.currentCurrency** with the requested currency model as [CurrencyModel](#CurrencyModel)

**Kind**: instance method of [<code>Culture</code>](#Culture)  

| Param | Type | Description |
| --- | --- | --- |
| currentCurrency | [<code>CurrencyModel</code>](#CurrencyModel) | the requested currency to set as the current currency |

<a name="Culture+setCurrentCultureByLanguage"></a>

### culture.setCurrentCultureByLanguage(languageCode)
Set **state.currentCurrency** according the the language code requested

**Kind**: instance method of [<code>Culture</code>](#Culture)  

| Param | Type | Description |
| --- | --- | --- |
| languageCode | <code>string</code> | the requested language code |

<a name="Culture+getConvertedPrices"></a>

### culture.getConvertedPrices(priceModel) ⇒ [<code>PriceModel</code>](#PriceModel)
Get the converted price according to the current currency in the state

**Kind**: instance method of [<code>Culture</code>](#Culture)  
**Returns**: [<code>PriceModel</code>](#PriceModel) - - price, tax and priceIncludingTax that are converted by the current currency  

| Param | Type | Description |
| --- | --- | --- |
| priceModel | [<code>ProductPriceModel</code>](#ProductPriceModel) | the price model to be converted |

<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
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

<a name="ProductPriceModel"></a>

## ProductPriceModel : <code>Object</code>
Provides information about a product's price and tax.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Price | <code>number</code> | The price of the product excluding tax, in the store's primary currency. |
| Tax | <code>number</code> | The tax of the product, in the store's primary currency. |

<a name="PriceModel"></a>

## PriceModel : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| price | <code>number</code> | Price |
| tax | <code>number</code> | Tax |
| priceIncludingTax | <code>number</code> | priceIncludingTax that are converted by the current currency |

