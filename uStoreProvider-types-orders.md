## Typedefs

<dl>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#OrderItemPropertyModel">OrderItemPropertyModel</a> : <code>Object</code></dt>
<dd><p>Added/updated Dial Value</p>
</dd>
<dt><a href="#SubOrderItemModel">SubOrderItemModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a component order item.</p>
</dd>
<dt><a href="#OrderItemModel">OrderItemModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an order item.</p>
</dd>
<dt><a href="#ProductPriceModel">ProductPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s price and tax.</p>
</dd>
<dt><a href="#OrderItemPriceModel">OrderItemPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an order item&#39;s price and tax.</p>
</dd>
<dt><a href="#OrderItemStatusModel">OrderItemStatusModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an order item&#39;s submission status.</p>
</dd>
<dt><a href="#OrderApprovalModel">OrderApprovalModel</a> : <code>Object</code></dt>
<dd><p>Provides the order approval information.</p>
</dd>
<dt><a href="#CartItemPropertyModel">CartItemPropertyModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product&#39;s property for cart.</p>
</dd>
<dt><a href="#ProductUnitTypeModel">ProductUnitTypeModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product unit type.</p>
</dd>
<dt><a href="#ProductUnitModel">ProductUnitModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product unit.<br/> The unit can be a single item, multiple items or a pack of items.</p>
</dd>
<dt><a href="#CartProductModel">CartProductModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a product.</p>
</dd>
<dt><a href="#CartSubItemModel">CartSubItemModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the subitem of the cart item.</p>
</dd>
<dt><a href="#CartItemThumbnailModel">CartItemThumbnailModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the thumbnail of the cart item.</p>
</dd>
<dt><a href="#AttributeModel">AttributeModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an attribute.</p>
</dd>
<dt><a href="#CartItemModel">CartItemModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the cart item.</p>
</dd>
<dt><a href="#CartModel">CartModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the cart of the user.</p>
</dd>
<dt><a href="#ErrorModel">ErrorModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an error.</p>
</dd>
<dt><a href="#CartItemValidationModel">CartItemValidationModel</a> : <code>Object</code></dt>
<dd><p>Provides information about an error of the order item.</p>
</dd>
<dt><a href="#CartItemPriceModel">CartItemPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides pricing information for a Shopping Cart item.</p>
</dd>
<dt><a href="#CartPriceModel">CartPriceModel</a> : <code>Object</code></dt>
<dd><p>Provides pricing information for the Shopping Cart.</p>
</dd>
<dt><a href="#CartItemUpdateModel">CartItemUpdateModel</a> : <code>Object</code></dt>
<dd><p>Provides information that can be updated for the cart item.</p>
</dd>
<dt><a href="#WishListItemUpdateModel">WishListItemUpdateModel</a> : <code>Object</code></dt>
<dd><p>Provides information that can be updated for the wish list item.</p>
</dd>
<dt><a href="#CartListCreateResponseModel">CartListCreateResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides cart list DTO.</p>
</dd>
<dt><a href="#CartListDetailsModel">CartListDetailsModel</a> : <code>Object</code></dt>
<dd><p>Provides cart list DTO.</p>
</dd>
<dt><a href="#CartListCreateModel">CartListCreateModel</a> : <code>Object</code></dt>
<dd><p>Provides cart list model for create.</p>
</dd>
<dt><a href="#CartListModel">CartListModel</a> : <code>Object</code></dt>
<dd><p>Provides cart list DTO.</p>
</dd>
<dt><a href="#CartListExportResponseModel">CartListExportResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides information that was took from the export cart web-hook.</p>
</dd>
<dt><a href="#ActivityCreateResponseModel">ActivityCreateResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides the result of the activity creation.</p>
</dd>
<dt><a href="#UserOrdersSummaryModel">UserOrdersSummaryModel</a> : <code>Object</code></dt>
<dd><p>Provides a user&#39;s summary of orders.</p>
</dd>
<dt><a href="#FileInfoModel">FileInfoModel</a> : <code>Object</code></dt>
<dd><p>A representation of the file entity</p>
</dd>
<dt><a href="#OrderItemFileAttachmentPropertyModel">OrderItemFileAttachmentPropertyModel</a> : <code>Object</code></dt>
<dd><p>Added/updated Dial Value for FileAttachment.</p>
</dd>
<dt><a href="#DeliveryServicesModel">DeliveryServicesModel</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="DeliveryMethod"></a>

## DeliveryMethod : <code>enum</code>
Delivery methods

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| Shipping | <code>number</code> | <code>1</code> | Shipping delivery method |
| Mailing | <code>number</code> | <code>2</code> | Mailing delivery method |

<a name="ActivityStatus"></a>

## ActivityStatus : <code>enum</code>
Enum values present async activity status.

**Kind**: global enum  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| InProgress | <code>number</code> | <code>1</code> | 
| Completed | <code>number</code> | <code>2</code> | 
| Failed | <code>number</code> | <code>3</code> | 
| PartiallyFailed | <code>number</code> | <code>4</code> | 

<a name="ErrorType"></a>

## ErrorType : <code>enum</code>
Error type indication.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| InventoryExceeded | <code>number</code> | <code>1</code> | Indicates whether inventory for the selected product have been exceeded |
| InventoryOutOfStock | <code>number</code> | <code>2</code> | Indicates whether inventory for the selected product is Out Of Stock |
| InventoryDelayed | <code>number</code> | <code>3</code> | Indicates whether inventory for the selected product have been exceeded and delivery might be delayed |
| ProductNotAvailable | <code>number</code> | <code>4</code> | Indicates whether the selected product is not available |
| ProductComponentNotAvailable | <code>number</code> | <code>5</code> | Indicates whether one of the selected product components is not available |
| MaxUnitsExceeded | <code>number</code> | <code>6</code> | Indicates whether maximum quantity for the selected product have been exceeded |
| MinUnitsNotReached | <code>number</code> | <code>7</code> | Indicates whether minimum quantity for the selected product is not reached |
| MinUnitsNotReached | <code>number</code> | <code>8</code> | Indicates whether product units have been changed |
| MaxUnitsExceededForOrder | <code>number</code> | <code>9</code> | Indicates whether maximum quantity for the selected product have been exceeded |
| RecipientListModelInvalid | <code>number</code> | <code>10</code> | Indicates whether the selected recipient list model in not available |
| DeliveryMethodInvalid | <code>number</code> | <code>11</code> | Indicates whether the selected delivery method in not available |
| GdprFilesDeleted | <code>number</code> | <code>12</code> | Indicates whether order item files have been deleted by GDPR |
| ProductOptionsChanged | <code>number</code> | <code>13</code> | Indicates whether product properties options have been changed |
| InventoryComponentOutOfStock | <code>number</code> | <code>14</code> | Indicates whether inventory of the selected product components is Out Of Stock |
| ForcedSplitShipping | <code>number</code> | <code>15</code> | Indicates whether split shipping is forced by property selection |

<a name="ErrorLevel"></a>

## ErrorLevel : <code>enum</code>
Indicates error level.

**Kind**: global enum  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| Warning | <code>number</code> | <code>1</code> | Low error level. |
| Error | <code>number</code> | <code>2</code> | High error level. |

<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
<a name="OrderItemPropertyModel"></a>

## OrderItemPropertyModel : <code>Object</code>
Added/updated Dial Value

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the property. |
| Value | <code>Object</code> | The value of the property. |

<a name="SubOrderItemModel"></a>

## SubOrderItemModel : <code>Object</code>
Provides information about a component order item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| IsIncluded | <code>boolean</code> | TIndicates whether the component order item is included in the parent order item. |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| FriendlyID | <code>number</code> | The friendly ID of the order item. |
| ProductID | [<code>GUID</code>](#GUID) | The unique ID of the order item's product. |
| Quantity | <code>number</code> | The number of units of the product to be purchased in the order item. |
| Items | [<code>SubOrderItemModel</code>](#SubOrderItemModel) | The component order items of the order item. |
| DeliveryMethod | [<code>DeliveryMethod</code>](#DeliveryMethod) | The selected delivery method of the order item. |
| DeliveryServiceID | [<code>GUID</code>](#GUID) | The selected delivery service id of the order item. |
| Properties | [<code>OrderItemPropertyModel</code>](#OrderItemPropertyModel) | The order item's property values. |

<a name="OrderItemModel"></a>

## OrderItemModel : <code>Object</code>
Provides information about an order item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| FriendlyID | <code>number</code> | The friendly ID of the order item. |
| ProductID | [<code>GUID</code>](#GUID) | The unique ID of the order item's product. |
| Quantity | <code>number</code> | The number of units of the product to be purchased in the order item. |
| Items | [<code>SubOrderItemModel</code>](#SubOrderItemModel) | The component order items of the order item. |
| DeliveryMethod | [<code>DeliveryMethod</code>](#DeliveryMethod) | The selected delivery method of the order item. |
| DeliveryServiceID | [<code>GUID</code>](#GUID) | The selected delivery service id of the order item. |
| Properties | [<code>OrderItemPropertyModel</code>](#OrderItemPropertyModel) | The order item's property values. |

<a name="ProductPriceModel"></a>

## ProductPriceModel : <code>Object</code>
Provides information about a product's price and tax.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Price | <code>number</code> | The price of the product excluding tax, in the store's primary currency. |
| Tax | <code>number</code> | The tax of the product, in the store's primary currency. |

<a name="OrderItemPriceModel"></a>

## OrderItemPriceModel : <code>Object</code>
Provides information about an order item's price and tax.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Price | [<code>ProductPriceModel</code>](#ProductPriceModel) | The price of the order item. Includes delivery price. The value is undefined (equals null) if the user does not have permission to view the product price. |
| IsMinimumPrice | <code>boolean</code> | Indicates whether the price is the product's minimum price and not the actual price. The minimum price is returned when the actual price cannot be calculated. For an example, when a property does not have a valid value. |
| MailingFee | <code>number</code> | The price of mailing delivery of the order item. |
| ProductPrice | <code>number</code> | The price of the product. Does not include the delivery price. |

<a name="OrderItemStatusModel"></a>

## OrderItemStatusModel : <code>Object</code>
Provides information about an order item's submission status.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | <code>string</code> | The unique ID of the order item. |
| SubmittedDate | <code>date</code> | The date when the order item was submitted. |

<a name="OrderApprovalModel"></a>

## OrderApprovalModel : <code>Object</code>
Provides the order approval information.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OriginalOrderFriendlyID | <code>number</code> | The friendly ID of the original order. |
| OriginalOrderID | <code>string</code> | The ID of the original order. |

<a name="CartItemPropertyModel"></a>

## CartItemPropertyModel : <code>Object</code>
Provides information about a product's property for cart.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | The property name. |
| Value | <code>string</code> | The property value. |
| ComponentRange | <code>string</code> | Represents the page range when using a composite product. |
| ComponentName | <code>string</code> | The name of the component of the composite product. |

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

<a name="CartProductModel"></a>

## CartProductModel : <code>Object</code>
Provides information about a product.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ProductID | [<code>GUID</code>](#GUID) | The unique ID of the product. |
| Name | <code>string</code> | The name of the product. |
| CatalogNumber | <code>string</code> | The catalog number of the product. The value is undefined (equals null) if the user does not have permission to view the catalog number. |
| Unit | [<code>ProductUnitModel</code>](#ProductUnitModel) | Provides information about a product unit. The unit can be a single item, multiple items or a pack of items. |
| HasPricing | <code>boolean</code> | Indicates whether a price was defined for the product. |

<a name="CartSubItemModel"></a>

## CartSubItemModel : <code>Object</code>
Provides information about the subitem of the cart item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Product | [<code>CartProductModel</code>](#CartProductModel) | The product of the cart subitem. |
| Quantity | <code>number</code> | The quantity of units of the product per parent container. |

<a name="CartItemThumbnailModel"></a>

## CartItemThumbnailModel : <code>Object</code>
Provides information about the thumbnail of the cart item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Url | <code>string</code> | The URL for providing file content of the image of the cart item. |

<a name="AttributeModel"></a>

## AttributeModel : <code>Object</code>
Provides information about an attribute.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | The name of the attribute. |
| Value | <code>string</code> | The value of the attribute. |

<a name="CartItemModel"></a>

## CartItemModel : <code>Object</code>
Provides information about the cart item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | <code>string</code> | The unique ID of the order item. |
| Product | [<code>CartProductModel</code>](#CartProductModel) | The product of the cart item. |
| Nickname | <code>string</code> | The nickname of the cart item. |
| Checked | <code>boolean</code> | Indicates whether the cart item is checked. |
| OriginalOrderFriendlyID | <code>number</code> | The friendly ID of original order. Can be null. It contains EncryptedOrderID (can be displayed in the UI) in case the orderItem was duplicated from an existing order. |
| EditUrl | <code>string</code> | The URL for editing the order item. |
| QuantityPerRecipient | <code>number</code> | The quantity of units of the product per recipient. Can be null in case of the dynamic product configured: Copies per record are based on "Value Defined in Process Job" |
| NumRecipients | <code>number</code> | The total number of the recipients. |
| Quantity | <code>number</code> | The number of units of the product to be purchased in the cart item. |
| Properties | [<code>Array.&lt;CartItemPropertyModel&gt;</code>](#CartItemPropertyModel) | The cart item's property values. |
| SubItems | [<code>Array.&lt;CartSubItemModel&gt;</code>](#CartSubItemModel) | The list of cart subitems of the cart item. |
| Thumbnail | [<code>CartItemThumbnailModel</code>](#CartItemThumbnailModel) | The cart item thumbnail information. |
| ProofStatus | [<code>ActivityStatus</code>](#ActivityStatus) | The cart item's proof status. |
| Attributes | [<code>Array.&lt;AttributeModel&gt;</code>](#AttributeModel) | The cart item's attributes. |

<a name="CartModel"></a>

## CartModel : <code>Object</code>
Provides information about the cart of the user.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderApproval | [<code>OrderApprovalModel</code>](#OrderApprovalModel) | The order approval information. Can be null if there is no approval. |
| CheckoutUrl | <code>string</code> | The URL to the first page of the checkout wizard. |
| Items | [<code>Array.&lt;CartItemModel&gt;</code>](#CartItemModel) | The list of the items in the cart. |
| Description | <code>string</code> | The text that will be displayed in the Shopping Cart. |
| Activities | <code>Array</code> | Active background tasks of the current user, related to the shopping cart |

<a name="ErrorModel"></a>

## ErrorModel : <code>Object</code>
Provides information about an error.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Type | [<code>ErrorType</code>](#ErrorType) | The type of the error |
| Level | [<code>ErrorLevel</code>](#ErrorLevel) | The level of the error |
| Message | <code>string</code> | The message of the error |

<a name="CartItemValidationModel"></a>

## CartItemValidationModel : <code>Object</code>
Provides information about an error of the order item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | <code>string</code> | The unique ID of the order item. |
| Error | <code>string</code> | The error details. |

<a name="CartItemPriceModel"></a>

## CartItemPriceModel : <code>Object</code>
Provides pricing information for a Shopping Cart item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| Price | <code>number</code> | The price of the order item. |
| Tax | <code>number</code> | The tax of the order item. |
| IsChanged | <code>boolean</code> | Indicates whether the product price configuration has been changed |
| IsValid | <code>boolean</code> | Indicates whether the order item price is valid |

<a name="CartPriceModel"></a>

## CartPriceModel : <code>Object</code>
Provides pricing information for the Shopping Cart.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Items | [<code>Array.&lt;CartItemPriceModel&gt;</code>](#CartItemPriceModel) | Provides pricing information for the Shopping Cart items. |

<a name="CartItemUpdateModel"></a>

## CartItemUpdateModel : <code>Object</code>
Provides information that can be updated for the cart item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| OrderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| IsChecked | <code>boolean</code> | Indicates whether the item is marked in the cart. If null is specified, the value does not change, the original value is preserved. |
| Nickname | <code>string</code> | The nickname of the cart item. If null is specified, the value does not change, the original value is preserved. |
| ListID | [<code>GUID</code>](#GUID) | The unique ID of the submission list. |

<a name="WishListItemUpdateModel"></a>

## WishListItemUpdateModel : <code>Object</code>
Provides information that can be updated for the wish list item.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Nickname | <code>string</code> | The nickname of the wish list item. If null is specified, the value does not change, the original value is preserved. |

<a name="CartListCreateResponseModel"></a>

## CartListCreateResponseModel : <code>Object</code>
Provides cart list DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | Cart list ID. |
| ExternalID | <code>string</code> | Cart list external ID. |
| Name | <code>string</code> | Cart name. |
| ExternalUrl | <code>string</code> | Cart list external URL. |
| ExportDate | <code>Date</code> | Cart list export date. |
| ModificationDate | <code>Date</code> | Cart list modification date. |
| SortingDate | <code>Date</code> | Cart list sorting date. |

<a name="CartListDetailsModel"></a>

## CartListDetailsModel : <code>Object</code>
Provides cart list DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | Cart list ID. |
| ExternalID | <code>string</code> | Cart list external ID. |
| Name | <code>string</code> | Cart list name. |
| ExternalUrl | <code>string</code> | Cart list external URL. |
| IsDeleted | <code>boolean</code> | Flag that indicate is cart list was deleted. |
| ExportDate | <code>Date</code> | Cart list export date. |
| ModificationDate | <code>Date</code> | Cart list modification date. |
| SortingDate | <code>Date</code> | Cart list sorting date. |
| ItemValidations | [<code>Array.&lt;CartItemValidationModel&gt;</code>](#CartItemValidationModel) | Cart list's validation summary for the assigned order product(s). |
| ItemPrices | [<code>Array.&lt;CartItemPriceModel&gt;</code>](#CartItemPriceModel) | Cart list's pricing info for the assigned order product(s). |

<a name="CartListCreateModel"></a>

## CartListCreateModel : <code>Object</code>
Provides cart list model for create.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Name | <code>string</code> | Cart list name. Required. Unique. |
| ExternalID | <code>string</code> | Cart list external ID. Optional. |
| ExternalUrl | <code>string</code> | Cart list external URL. Optional. |

<a name="CartListModel"></a>

## CartListModel : <code>Object</code>
Provides cart list DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | Cart list ID. |
| ExternalID | <code>string</code> | Cart list external ID. |
| Name | <code>string</code> | Cart list name. |
| ExternalUrl | <code>string</code> | Cart list external URL. |
| ExportDate | <code>Date</code> | Cart list export date. |
| ModificationDate | <code>Date</code> | Cart list modification date. |
| SortingDate | <code>Date</code> | Cart list sorting date. |
| ItemsCount | <code>number</code> | Amount of the order products assigned to the cart list. |

<a name="CartListExportResponseModel"></a>

## CartListExportResponseModel : <code>Object</code>
Provides information that was took from the export cart web-hook.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ExternalUrl | <code>string</code> | External URL from the cart export web-hook. |
| RedirectUrl | <code>string</code> | Redirect URL from the cart export web-hook. |
| ExportDate | <code>Date</code> | Export date from the cart export web-hook. |

<a name="ActivityCreateResponseModel"></a>

## ActivityCreateResponseModel : <code>Object</code>
Provides the result of the activity creation.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ActivityID | [<code>GUID</code>](#GUID) | The unique ID of the activity |

<a name="UserOrdersSummaryModel"></a>

## UserOrdersSummaryModel : <code>Object</code>
Provides a user's summary of orders.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| RejectedOrderCount | <code>number</code> | The number of rejected orders of the user. |
| PendingApprovalOrderCount | <code>number</code> | The number of orders pending for approval by the user. |

<a name="FileInfoModel"></a>

## FileInfoModel : <code>Object</code>
A representation of the file entity

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| FileName | <code>string</code> | The name of the file. |
| Size | <code>number</code> | The size of the file in KB, rounded up to the smallest following integer value. |

<a name="OrderItemFileAttachmentPropertyModel"></a>

## OrderItemFileAttachmentPropertyModel : <code>Object</code>
Added/updated Dial Value for FileAttachment.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| FileInfoList | [<code>Array.&lt;FileInfoModel&gt;</code>](#FileInfoModel) | Additional information on the file. |
| ID | <code>string</code> | The unique ID of the property. |
| Value | <code>Object</code> | The value of the property. |

<a name="DeliveryServicesModel"></a>

## DeliveryServicesModel : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| ID | [<code>GUID</code>](#GUID) | 
| Name | <code>string</code> | 

