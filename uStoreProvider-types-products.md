## Typedefs

<dl>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#ProductInventoryModel">ProductInventoryModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product inventory.</p>
</dd>
<dt><a href="#ProductUnitTypeModel">ProductUnitTypeModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product unit type.</p>
</dd>
<dt><a href="#ProductUnitModel">ProductUnitModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product unit.<br/> The unit can be a single item, multiple items or a pack of items.</p>
</dd>
<dt><a href="#ProductPriceModel">ProductPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s price and tax.</p>
</dd>
<dt><a href="#SeoConfigurationModel">SeoConfigurationModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the SEO configuration of a category or product.</p>
</dd>
<dt><a href="#ProductQuantityItemModel">ProductQuantityItemModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s quantity option.</p>
</dd>
<dt><a href="#ProductQuantityModel">ProductQuantityModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s quantity configuration.</p>
</dd>
<dt><a href="#ProductConfigurationModel">ProductConfigurationModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s configuration.</p>
</dd>
<dt><a href="#ProductModel">ProductModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product.</p>
</dd>
<dt><a href="#ProductDetailsModel">ProductDetailsModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product, including additional data such as SEO configuration.</p>
</dd>
<dt><a href="#ProductListModel">ProductListModel</a> : <code>Object</code></dt>
<dd><p>Provides a list of products according to the pagination.</p>
</dd>
<dt><a href="#ThumbnailModel">ThumbnailModel</a> : <code>Object</code></dt>
<dd><p>Provides information about thumbnail.</p>
</dd>
<dt><a href="#ThumbnailsModel">ThumbnailsModel</a> : <code>Object</code></dt>
<dd><p>Provides information about thumbnails.</p>
</dd>
<dt><a href="#OrderItemPropertyModel">OrderItemPropertyModel</a> : <code>Object</code></dt>
<dd><p>Added/updated Dial Value</p>
</dd>
<dt><a href="#CreatePreviewRequestModel">CreatePreviewRequestModel</a> : <code>Object</code></dt>
<dd><p>Request model with the data for the preview (fast-proof or immediate) uProduce job.</p>
</dd>
<dt><a href="#OutputItemModel">OutputItemModel</a> : <code>Object</code></dt>
<dd><p>Provides DTO for preview files.</p>
</dd>
<dt><a href="#PreviewResponseModel">PreviewResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides preview DTO.</p>
</dd>
<dt><a href="#ProofResponseModel">ProofResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides proof DTO.</p>
</dd>
<dt><a href="#ProofStatusModel">ProofStatusModel</a> : <code>Object</code></dt>
<dd><p>Provides information about proof status</p>
</dd>
</dl>

<a name="ProductType"></a>

## ProductType : <code>enum</code>
Product types.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| Dynamic | <code>number</code> | <code>1</code> | Dynamic product. |
| Static | <code>number</code> | <code>2</code> | Static product. |
| Email | <code>number</code> | <code>3</code> | Email product |
| Uploaded | <code>number</code> | <code>4</code> | Uploaded product. |
| Composite | <code>number</code> | <code>5</code> | Composite product. |
| DynamicWithPurl | <code>number</code> | <code>6</code> | Dynamic product with PURL. |
| EmailWithPurl | <code>number</code> | <code>7</code> | Email product with PURL. |
| CircleProject | <code>number</code> | <code>8</code> | Circle project's product. |
| PrintTouchPoint | <code>number</code> | <code>9</code> | Print touchpoint's product. |
| EmailTouchPoint | <code>number</code> | <code>10</code> | Email touchpoint's product. |
| WebTouchPoint | <code>number</code> | <code>11</code> | Web touchpoint's product. |
| PdfOnDemandTouchPoint | <code>number</code> | <code>12</code> | PDF on-demand touchpoint's product. |
| TriggeredEmailTouchPoint | <code>number</code> | <code>13</code> | Triggered email touchpoint's product. |
| Kit | <code>number</code> | <code>14</code> | Kit product. |

<a name="ActivityStatus"></a>

## ActivityStatus : <code>enum</code>
Enum values present async activity status

**Kind**: global enum  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| InProgress | <code>number</code> | <code>1</code> | 
| Completed | <code>number</code> | <code>2</code> | 
| Failed | <code>number</code> | <code>3</code> | 
| PartiallyFailed | <code>number</code> | <code>4</code> | 

<a name="OutputFormat"></a>

## OutputFormat : <code>enum</code>
Enum values present uProduce job output format.

**Kind**: global enum  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| Undefined | <code>number</code> | <code>0</code> | 
| PDF | <code>number</code> | <code>1</code> | 
| JPG | <code>number</code> | <code>2</code> | 

<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
<a name="ProductInventoryModel"></a>

## ProductInventoryModel : <code>Object</code>
Provides information about a product inventory.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Quantity | <code>number</code> | The number of units available in the inventory. |
| AllowOutOfStockPurchase | <code>boolean</code> | Indicates whether ordering is allowed, despite the inventory being out-of-stock. |

<a name="ProductUnitTypeModel"></a>

## ProductUnitTypeModel : <code>Object</code>
Provides information about a product unit type.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | The singular form of the product unit name (e.g. "Box", "Item", "Pack", "Piece"). |
| PluralName | <code>string</code> | The plural form of the product unit name (e.g. "Boxes", "Items", "Packs", "Pieces"). |

<a name="ProductUnitModel"></a>

## ProductUnitModel : <code>Object</code>
Provides information about a product unit.<br/> The unit can be a single item, multiple items or a pack of items.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ItemQuantity | <code>number</code> | The number of items that make up the unit. |
| ItemType | [<code>ProductUnitTypeModel</code>](#ProductUnitTypeModel) | The type of item. |
| PackType | [<code>ProductUnitTypeModel</code>](#ProductUnitTypeModel) | The type of pack. The value is undefined (equals null) for units that are not sold in packs. |

<a name="ProductPriceModel"></a>

## ProductPriceModel : <code>Object</code>
Provides information about a product's price and tax.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Price | <code>number</code> | The price of the product excluding tax, in the store's primary currency. |
| Tax | <code>number</code> | The tax of the product, in the store's primary currency. |

<a name="SeoConfigurationModel"></a>

## SeoConfigurationModel : <code>Object</code>
Provides information about the SEO configuration of a category or product.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Title | <code>string</code> | The title of a webpage. |
| Description | <code>string</code> | The description of a webpage. |

<a name="ProductQuantityItemModel"></a>

## ProductQuantityItemModel : <code>Object</code>
Provides information about a product's quantity option.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | The quantity option name. |
| Value | <code>number</code> | The quantity option value. |

<a name="ProductQuantityModel"></a>

## ProductQuantityModel : <code>Object</code>
Provides information about a product's quantity configuration.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Minimum | <code>number</code> | The minimum number of units that can be purchased. |
| Maximum | <code>number</code> | The maximum number of units that can be purchased. |
| Changeable | <code>boolean</code> | Indicates whether the shopper can select the number of units to be purchased. |
| Options | [<code>Array.&lt;ProductQuantityItemModel&gt;</code>](#ProductQuantityItemModel) | The list of the available quantities. |

<a name="ProductConfigurationModel"></a>

## ProductConfigurationModel : <code>Object</code>
Provides information about a product's configuration.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| AllowQuickAddToCart | <code>boolean</code> | Indicates whether the shopper can quick add product to cart from list |
| Quantity | [<code>ProductQuantityModel</code>](#ProductQuantityModel) | The configuration of the product's quantity. |
| Properties | [<code>Array.&lt;ProductQuantityModel&gt;</code>](#ProductQuantityModel) | The properties of the product. |

<a name="ProductModel"></a>

## ProductModel : <code>Object</code>
Provides information about a product.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the product. |
| FriendlyID | <code>number</code> | The friendly ID of the product. |
| Name | <code>string</code> | The name of the product. |
| ShortDescription | <code>string</code> | The short description of the product. |
| Description | <code>string</code> | The full description of the product. |
| ExternalID | <code>string</code> | The ID of the product in an external application. |
| CatalogNumber | <code>string</code> | The catalog number of the product. The value is undefined (equals null) if the user does not have permission to view the catalog number. |
| HasPricing | <code>boolean</code> | Indicates whether a price was defined for the product. |
| ImageUrl | <code>string</code> | The URL of the product image. |
| Thumbnails | <code>Array.&lt;string&gt;</code> | The product thumbnails. |
| Inventory | [<code>ProductInventoryModel</code>](#ProductInventoryModel) | The inventory of the product. The value is undefined (equals null) if the user does not have permission to view the product inventory. |
| Unit | [<code>ProductUnitModel</code>](#ProductUnitModel) | The unit of the product. |
| MinimumQuantity | <code>number</code> | The minimum number of units that can be purchased. |
| MinimumPrice | [<code>ProductPriceModel</code>](#ProductPriceModel) | The minimum price of the product. The value is undefined (equals null) if the user does not have permission to view the product price. |
| Type | [<code>ProductType</code>](#ProductType) | The type of the product. |
| Configuration | [<code>ProductConfigurationModel</code>](#ProductConfigurationModel) | The configuration of the product. |

<a name="ProductDetailsModel"></a>

## ProductDetailsModel : <code>Object</code>
Provides information about a product, including additional data such as SEO configuration.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| SeoConfiguration | [<code>SeoConfigurationModel</code>](#SeoConfigurationModel) | The SEO configuration. |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the product. |
| FriendlyID | <code>number</code> | The friendly ID of the product. |
| Name | <code>string</code> | The name of the product. |
| ShortDescription | <code>string</code> | The short description of the product. |
| Description | <code>string</code> | The full description of the product. |
| ExternalID | <code>string</code> | The ID of the product in an external application. |
| CatalogNumber | <code>string</code> | The catalog number of the product. The value is undefined (equals null) if the user does not have permission to view the catalog number. |
| HasPricing | <code>boolean</code> | Indicates whether a price was defined for the product. |
| ImageUrl | <code>string</code> | The URL of the product image. |
| Thumbnails | <code>Array.&lt;string&gt;</code> | The product thumbnails. |
| Inventory | [<code>ProductInventoryModel</code>](#ProductInventoryModel) | The inventory of the product. The value is undefined (equals null) if the user does not have permission to view the product inventory. |
| Unit | [<code>ProductUnitModel</code>](#ProductUnitModel) | The unit of the product. |
| MinimumQuantity | <code>number</code> | The minimum number of units that can be purchased. |
| MinimumPrice | [<code>ProductPriceModel</code>](#ProductPriceModel) | The minimum price of the product. The value is undefined (equals null) if the user does not have permission to view the product price. |
| Type | [<code>ProductType</code>](#ProductType) | The type of the product. |
| Configuration | [<code>ProductConfigurationModel</code>](#ProductConfigurationModel) | The configuration of the product. |

<a name="ProductListModel"></a>

## ProductListModel : <code>Object</code>
Provides a list of products according to the pagination.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Products | [<code>Array.&lt;ProductModel&gt;</code>](#ProductModel) | The list of the products according to the pagination. |
| Count | <code>number</code> | The total number of products without pagination. |

<a name="ThumbnailModel"></a>

## ThumbnailModel : <code>Object</code>
Provides information about thumbnail.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Url | <code>string</code> | The URL of the thumbnail. |
| DisplayName | <code>string</code> | The name of the thumbnail. |

<a name="ThumbnailsModel"></a>

## ThumbnailsModel : <code>Object</code>
Provides information about thumbnails.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Thumbnails | [<code>Array.&lt;ThumbnailModel&gt;</code>](#ThumbnailModel) | A thumbnail list representation. |

<a name="OrderItemPropertyModel"></a>

## OrderItemPropertyModel : <code>Object</code>
Added/updated Dial Value

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | <code>string</code> | The unique ID of the property. |
| Value | <code>Object</code> | The value of the property. |

<a name="CreatePreviewRequestModel"></a>

## CreatePreviewRequestModel : <code>Object</code>
Request model with the data for the preview (fast-proof or immediate) uProduce job.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Properties | [<code>Array.&lt;OrderItemPropertyModel&gt;</code>](#OrderItemPropertyModel) | Customization values |

<a name="OutputItemModel"></a>

## OutputItemModel : <code>Object</code>
Provides DTO for preview files.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Url | <code>string</code> | Preview file URL. |
| Title | <code>string</code> | Localized title for the proof output file |

<a name="PreviewResponseModel"></a>

## PreviewResponseModel : <code>Object</code>
Provides preview DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| PreviewID | [<code>GUID</code>](#GUID) | Preview ID. |
| Status | [<code>ActivityStatus</code>](#ActivityStatus) | Production status. |
| Format | [<code>OutputFormat</code>](#OutputFormat) | Preview format. |
| Items | [<code>Array.&lt;OutputItemModel&gt;</code>](#OutputItemModel) | Collection of the preview files. |

<a name="ProofResponseModel"></a>

## ProofResponseModel : <code>Object</code>
Provides proof DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ProofID | [<code>GUID</code>](#GUID) | Preview ID. |
| Status | [<code>ActivityStatus</code>](#ActivityStatus) | Production status. |
| Format | [<code>OutputFormat</code>](#OutputFormat) | Preview format. |
| Items | [<code>Array.&lt;OutputItemModel&gt;</code>](#OutputItemModel) | Collection of the preview files. |

<a name="ProofStatusModel"></a>

## ProofStatusModel : <code>Object</code>
Provides information about proof status

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item |
| Status | [<code>ActivityStatus</code>](#ActivityStatus) | The status of the proof |
| ThumbnailUrl | <code>string</code> | The thumbnail url of the proof |

