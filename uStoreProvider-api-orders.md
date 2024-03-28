## Constants

<dl>
<dt><a href="#getUserOrdersSummary">getUserOrdersSummary</a> ⇒ <code><a href="#UserOrdersSummaryModel">Promise.&lt;UserOrdersSummaryModel&gt;</a></code></dt>
<dd><p>Gets the summary of orders of the currently logged-in user, who is identified by the provided security token.</p>
</dd>
<dt><a href="#getDeliveryServices">getDeliveryServices</a> ⇒ <code><a href="#MailingServicesModel">Promise.&lt;MailingServicesModel&gt;</a></code></dt>
<dd><p>Gets collection of delivery services</p>
</dd>
<dt><a href="#uploadFile">uploadFile</a> ⇒ <code><a href="#OrderItemFileAttachmentPropertyModel">Promise.&lt;OrderItemFileAttachmentPropertyModel&gt;</a></code></dt>
<dd><p>Appends files to the order item property.</p>
</dd>
<dt><a href="#deleteFiles">deleteFiles</a> ⇒ <code><a href="#OrderItemFileAttachmentPropertyModel">Promise.&lt;OrderItemFileAttachmentPropertyModel&gt;</a></code></dt>
<dd><p>Delete files of the order item property</p>
</dd>
<dt><a href="#getRepositoryDetails">getRepositoryDetails</a> ⇒ <code><a href="#FileRepositoriesDetails">Promise.&lt;FileRepositoriesDetails&gt;</a></code></dt>
<dd><p>Gets repository details</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#addOrderItem">addOrderItem(productID)</a> ⇒ <code><a href="#OrderItemModel">Promise.&lt;OrderItemModel&gt;</a></code></dt>
<dd><p>Creates a draft order item of a product.</p>
</dd>
<dt><a href="#getOrderItem">getOrderItem(orderItemID)</a> ⇒ <code><a href="#OrderItemModel">Promise.&lt;OrderItemModel&gt;</a></code></dt>
<dd><p>Gets the order item that has not been submitted by its unique ID.</p>
</dd>
<dt><a href="#updateOrderItem">updateOrderItem(orderItemID, orderItem)</a> ⇒ <code><a href="#OrderItemModel">Promise.&lt;OrderItemModel&gt;</a></code></dt>
<dd><p>Updates the order item that has not been submitted.</p>
</dd>
<dt><a href="#getPriceOrderItem">getPriceOrderItem(orderItemID, orderItem)</a> ⇒ <code><a href="#OrderItemPriceModel">Promise.&lt;OrderItemPriceModel&gt;</a></code></dt>
<dd><p>Gets the price of the order item that has not been submitted.</p>
</dd>
<dt><a href="#reorder">reorder(orderItemID)</a> ⇒ <code><a href="#OrderItemModel">Promise.&lt;OrderItemModel&gt;</a></code></dt>
<dd><p>Reorders the submitted order item.</p>
</dd>
<dt><a href="#getLastOrder">getLastOrder(productID)</a> ⇒ <code><a href="#OrderItemPriceModel">Promise.&lt;OrderItemPriceModel&gt;</a></code></dt>
<dd><p>Gets the information about the last submitted order item of a product.</p>
</dd>
<dt><a href="#addToCart">addToCart(orderItemID)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Moves the order item to the user&#39;s shopping cart.</p>
</dd>
<dt><a href="#saveForLater">saveForLater(orderItemID)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Moves the order item to the user&#39;s wish list</p>
</dd>
<dt><a href="#getCartInfo">getCartInfo(listId)</a> ⇒ <code><a href="#CartModel">Promise.&lt;CartModel&gt;</a></code></dt>
<dd><p>Gets the general cart information of the current user.</p>
</dd>
<dt><a href="#getWishListInfo">getWishListInfo()</a> ⇒ <code><a href="#CartItemModelArray">Promise.&lt;CartItemModelArray&gt;</a></code></dt>
<dd><p>Gets the wish list information of the current user.</p>
</dd>
<dt><a href="#deleteCartItem">deleteCartItem(orderItemID)</a></dt>
<dd><p>Deletes the order item from the Cart, Wish list or Drafts.</p>
</dd>
<dt><a href="#clearCart">clearCart(orderItemIds, listId)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Clears the cart of the current user.</p>
</dd>
<dt><a href="#clearWishlist">clearWishlist(orderItemIds)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Clears the wish list of the current user.</p>
</dd>
<dt><a href="#validateCart">validateCart(isChecked, listId)</a> ⇒ <code><a href="#CartItemValidationModelArray">Promise.&lt;CartItemValidationModelArray&gt;</a></code></dt>
<dd><p>Validates the cart of the current user.</p>
</dd>
<dt><a href="#validateWishList">validateWishList()</a> ⇒ <code><a href="#CartItemValidationModelArray">Promise.&lt;CartItemValidationModelArray&gt;</a></code></dt>
<dd><p>Validates the wish list of the current user.</p>
</dd>
<dt><a href="#getCartPricingInfo">getCartPricingInfo(isChecked, listId)</a> ⇒ <code><a href="#CartPriceModel">Promise.&lt;CartPriceModel&gt;</a></code></dt>
<dd><p>Gets the cart pricing information of the current user.</p>
</dd>
<dt><a href="#getWishListPricingInfo">getWishListPricingInfo()</a> ⇒ <code><a href="#CartPriceModel">Promise.&lt;CartPriceModel&gt;</a></code></dt>
<dd><p>Gets the wish list pricing information of the current user.</p>
</dd>
<dt><a href="#updateCartItem">updateCartItem(orderItemID, orderItem)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Updates the item of the cart of the current user.</p>
</dd>
<dt><a href="#updateWishListItem">updateWishListItem(orderItemID, orderItem)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Updates the item of the wish list of the current user.</p>
</dd>
<dt><a href="#updateCart">updateCart(cartItem)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Updates the items of the cart of the current user.</p>
</dd>
<dt><a href="#createCartList">createCartList(name, externalId, externalUrl)</a> ⇒ <code><a href="#CartListCreateResponseModel">Promise.&lt;CartListCreateResponseModel&gt;</a></code></dt>
<dd><p>Creates new cart list.</p>
</dd>
<dt><a href="#getListId">getListId(externalId)</a> ⇒ <code><a href="#GUID">Promise.&lt;GUID&gt;</a></code></dt>
<dd><p>Gets cart list ID be the external ID.</p>
</dd>
<dt><a href="#getListInfo">getListInfo(listId)</a> ⇒ <code><a href="#CartListDetailsModel">Promise.&lt;CartListDetailsModel&gt;</a></code></dt>
<dd><p>Gets detailed information about cart list by cart list ID.</p>
</dd>
<dt><a href="#getLists">getLists()</a> ⇒ <code><a href="#CartListModelArray">Promise.&lt;CartListModelArray&gt;</a></code></dt>
<dd><p>Creates new cart list.</p>
</dd>
<dt><a href="#deleteList">deleteList(listId)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Deletes cart list by ID.</p>
</dd>
<dt><a href="#exportList">exportList(listId)</a> ⇒ <code><a href="#CartListExportResponseModel">Promise.&lt;CartListExportResponseModel&gt;</a></code></dt>
<dd><p>Exports cart list data by ID to the 3rd party service that was assigned to the store.</p>
</dd>
<dt><a href="#renameList">renameList(listId, title)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Update cart name data by ID.</p>
</dd>
<dt><a href="#revertModifications">revertModifications()</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Reverts user&#39;s cart modification.</p>
</dd>
<dt><a href="#duplicateItem">duplicateItem(orderItemID)</a> ⇒ <code><a href="#ActivityCreateResponseModel">Promise.&lt;ActivityCreateResponseModel&gt;</a></code></dt>
<dd><p>Duplicates the cart item.</p>
</dd>
<dt><a href="#duplicateList">duplicateList(listId)</a> ⇒ <code><a href="#ActivityCreateResponseModel">Promise.&lt;ActivityCreateResponseModel&gt;</a></code></dt>
<dd><p>Duplicates cart list by ID.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#MailingServicesModel">MailingServicesModel</a></dt>
<dd><p>Gets collection of delivery services</p>
</dd>
<dt><a href="#FilesTypeModel">FilesTypeModel</a></dt>
<dd></dd>
<dt><a href="#FileRepositoriesDetails">FileRepositoriesDetails</a></dt>
<dd></dd>
<dt><a href="#CartItemModelArray">CartItemModelArray</a> : <code><a href="#CartItemModel">Array.&lt;CartItemModel&gt;</a></code></dt>
<dd><p>The wish list information</p>
</dd>
<dt><a href="#CartItemValidationModelArray">CartItemValidationModelArray</a> : <code><a href="#CartItemValidationModel">Array.&lt;CartItemValidationModel&gt;</a></code></dt>
<dd><p>Collection of CartItemValidationModel</p>
</dd>
<dt><a href="#CartListModelArray">CartListModelArray</a> : <code><a href="#CartListModel">Array.&lt;CartListModel&gt;</a></code></dt>
<dd><p>A collection of the cart list items.</p>
</dd>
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

<a name="getUserOrdersSummary"></a>

## getUserOrdersSummary ⇒ [<code>Promise.&lt;UserOrdersSummaryModel&gt;</code>](#UserOrdersSummaryModel)
Gets the summary of orders of the currently logged-in user, who is identified by the provided security token.

**Kind**: global constant  
**Returns**: [<code>Promise.&lt;UserOrdersSummaryModel&gt;</code>](#UserOrdersSummaryModel) - The summary of the orders of the currently logged in user.  
<a name="getDeliveryServices"></a>

## getDeliveryServices ⇒ [<code>Promise.&lt;MailingServicesModel&gt;</code>](#MailingServicesModel)
Gets collection of delivery services

**Kind**: global constant  
**Returns**: [<code>Promise.&lt;MailingServicesModel&gt;</code>](#MailingServicesModel) - Returns collection of delivery services  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the order item. |

<a name="uploadFile"></a>

## uploadFile ⇒ [<code>Promise.&lt;OrderItemFileAttachmentPropertyModel&gt;</code>](#OrderItemFileAttachmentPropertyModel)
Appends files to the order item property.

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| propertyID | [<code>GUID</code>](#GUID) | The unique ID of the property. |
| data | <code>File</code> |  |

<a name="deleteFiles"></a>

## deleteFiles ⇒ [<code>Promise.&lt;OrderItemFileAttachmentPropertyModel&gt;</code>](#OrderItemFileAttachmentPropertyModel)
Delete files of the order item property

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| propertyID | [<code>GUID</code>](#GUID) | The unique ID of the property. |
| names | <code>Array.&lt;string&gt;</code> | File names collection. |

<a name="getRepositoryDetails"></a>

## getRepositoryDetails ⇒ [<code>Promise.&lt;FileRepositoriesDetails&gt;</code>](#FileRepositoriesDetails)
Gets repository details

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| guid | [<code>GUID</code>](#GUID) | The unique ID |

<a name="addOrderItem"></a>

## addOrderItem(productID) ⇒ [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel)
Creates a draft order item of a product.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel) - Returns the created order item.  

| Param | Type | Description |
| --- | --- | --- |
| productID | <code>string</code> | The unique ID of the product. |

<a name="getOrderItem"></a>

## getOrderItem(orderItemID) ⇒ [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel)
Gets the order item that has not been submitted by its unique ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel) - Returns the requested order item.  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |

<a name="updateOrderItem"></a>

## updateOrderItem(orderItemID, orderItem) ⇒ [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel)
Updates the order item that has not been submitted.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel) - Returns the requested order item.  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the order item. |
| orderItem | [<code>OrderItemModel</code>](#OrderItemModel) | The order item model. |

<a name="getPriceOrderItem"></a>

## getPriceOrderItem(orderItemID, orderItem) ⇒ [<code>Promise.&lt;OrderItemPriceModel&gt;</code>](#OrderItemPriceModel)
Gets the price of the order item that has not been submitted.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemPriceModel&gt;</code>](#OrderItemPriceModel) - Returns the price of the provided order item model.  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the order item. |
| orderItem | [<code>OrderItemModel</code>](#OrderItemModel) | Provides information about an order item. |

<a name="reorder"></a>

## reorder(orderItemID) ⇒ [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel)
Reorders the submitted order item.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemModel&gt;</code>](#OrderItemModel) - Returns order item.  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the submitted order item. |

<a name="getLastOrder"></a>

## getLastOrder(productID) ⇒ [<code>Promise.&lt;OrderItemPriceModel&gt;</code>](#OrderItemPriceModel)
Gets the information about the last submitted order item of a product.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;OrderItemPriceModel&gt;</code>](#OrderItemPriceModel) - Returns the requested information about the last submitted order item.  

| Param | Type | Description |
| --- | --- | --- |
| productID | <code>string</code> | The unique ID of the product. |

<a name="addToCart"></a>

## addToCart(orderItemID) ⇒ <code>Promise.&lt;void&gt;</code>
Moves the order item to the user's shopping cart.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the order item. |

<a name="saveForLater"></a>

## saveForLater(orderItemID) ⇒ <code>Promise.&lt;void&gt;</code>
Moves the order item to the user's wish list

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the order item. |

<a name="getCartInfo"></a>

## getCartInfo(listId) ⇒ [<code>Promise.&lt;CartModel&gt;</code>](#CartModel)
Gets the general cart information of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartModel&gt;</code>](#CartModel) - Returns the general cart information of the current user.  

| Param | Type | Description |
| --- | --- | --- |
| listId | <code>string</code> | The unique identifier. |

<a name="getWishListInfo"></a>

## getWishListInfo() ⇒ [<code>Promise.&lt;CartItemModelArray&gt;</code>](#CartItemModelArray)
Gets the wish list information of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartItemModelArray&gt;</code>](#CartItemModelArray) - Returns the wish list information of the current user.  
<a name="deleteCartItem"></a>

## deleteCartItem(orderItemID)
Deletes the order item from the Cart, Wish list or Drafts.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | <code>string</code> | The unique ID of the order item. !!!globally unique identifier |

<a name="clearCart"></a>

## clearCart(orderItemIds, listId) ⇒ <code>Promise.&lt;void&gt;</code>
Clears the cart of the current user.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemIds | [<code>Array.&lt;GUID&gt;</code>](#GUID) | The list of the cart item identifiers. Can be null. If it is null then all cart items will be removed. |
| listId | <code>string</code> | The unique ID of the submission list. !!!globally unique identifier |

<a name="clearWishlist"></a>

## clearWishlist(orderItemIds) ⇒ <code>Promise.&lt;void&gt;</code>
Clears the wish list of the current user.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemIds | [<code>Array.&lt;GUID&gt;</code>](#GUID) | The list of the wish list item identifiers. Can be null. If it is null then all wish list items will be removed. |

<a name="validateCart"></a>

## validateCart(isChecked, listId) ⇒ [<code>Promise.&lt;CartItemValidationModelArray&gt;</code>](#CartItemValidationModelArray)
Validates the cart of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartItemValidationModelArray&gt;</code>](#CartItemValidationModelArray) - Collection of CartItemValidationModel  

| Param | Type |
| --- | --- |
| isChecked | <code>boolean</code> | 
| listId | [<code>GUID</code>](#GUID) | 

<a name="validateWishList"></a>

## validateWishList() ⇒ [<code>Promise.&lt;CartItemValidationModelArray&gt;</code>](#CartItemValidationModelArray)
Validates the wish list of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartItemValidationModelArray&gt;</code>](#CartItemValidationModelArray) - Collection of CartItemValidationModel  
<a name="getCartPricingInfo"></a>

## getCartPricingInfo(isChecked, listId) ⇒ [<code>Promise.&lt;CartPriceModel&gt;</code>](#CartPriceModel)
Gets the cart pricing information of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartPriceModel&gt;</code>](#CartPriceModel) - Returns cart pricing information of the current user.  

| Param | Type |
| --- | --- |
| isChecked | <code>boolean</code> | 
| listId | [<code>GUID</code>](#GUID) | 

<a name="getWishListPricingInfo"></a>

## getWishListPricingInfo() ⇒ [<code>Promise.&lt;CartPriceModel&gt;</code>](#CartPriceModel)
Gets the wish list pricing information of the current user.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartPriceModel&gt;</code>](#CartPriceModel) - Returns wish list pricing information.  
<a name="updateCartItem"></a>

## updateCartItem(orderItemID, orderItem) ⇒ <code>Promise.&lt;void&gt;</code>
Updates the item of the cart of the current user.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the cart item. |
| orderItem | [<code>CartItemUpdateModel</code>](#CartItemUpdateModel) | The cart item update model. |

<a name="updateWishListItem"></a>

## updateWishListItem(orderItemID, orderItem) ⇒ <code>Promise.&lt;void&gt;</code>
Updates the item of the wish list of the current user.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the wish list item. |
| orderItem | [<code>WishListItemUpdateModel</code>](#WishListItemUpdateModel) | The wish list item update model. |

<a name="updateCart"></a>

## updateCart(cartItem) ⇒ <code>Promise.&lt;void&gt;</code>
Updates the items of the cart of the current user.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| cartItem | [<code>Array.&lt;CartItemUpdateModel&gt;</code>](#CartItemUpdateModel) | The list of the cart items. |

<a name="createCartList"></a>

## createCartList(name, externalId, externalUrl) ⇒ [<code>Promise.&lt;CartListCreateResponseModel&gt;</code>](#CartListCreateResponseModel)
Creates new cart list.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartListCreateResponseModel&gt;</code>](#CartListCreateResponseModel) - Returns created cart list data.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Cart list name. Required. Unique. |
| externalId | <code>string</code> | Cart list external ID. Optional. |
| externalUrl | <code>string</code> | Cart list external URL. Optional. |

<a name="getListId"></a>

## getListId(externalId) ⇒ [<code>Promise.&lt;GUID&gt;</code>](#GUID)
Gets cart list ID be the external ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;GUID&gt;</code>](#GUID) - Returns cart list ID.  

| Param | Type | Description |
| --- | --- | --- |
| externalId | <code>string</code> | Cart list's external ID. |

<a name="getListInfo"></a>

## getListInfo(listId) ⇒ [<code>Promise.&lt;CartListDetailsModel&gt;</code>](#CartListDetailsModel)
Gets detailed information about cart list by cart list ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartListDetailsModel&gt;</code>](#CartListDetailsModel) - Returns detailed cart list data.  

| Param | Type | Description |
| --- | --- | --- |
| listId | [<code>GUID</code>](#GUID) | Cart list's ID. |

<a name="getLists"></a>

## getLists() ⇒ [<code>Promise.&lt;CartListModelArray&gt;</code>](#CartListModelArray)
Creates new cart list.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartListModelArray&gt;</code>](#CartListModelArray) - Returns collection of the cart list items.  
<a name="deleteList"></a>

## deleteList(listId) ⇒ <code>Promise.&lt;void&gt;</code>
Deletes cart list by ID.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| listId | [<code>GUID</code>](#GUID) | Cart list's ID. |

<a name="exportList"></a>

## exportList(listId) ⇒ [<code>Promise.&lt;CartListExportResponseModel&gt;</code>](#CartListExportResponseModel)
Exports cart list data by ID to the 3rd party service that was assigned to the store.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CartListExportResponseModel&gt;</code>](#CartListExportResponseModel) - Returns export results.  

| Param | Type | Description |
| --- | --- | --- |
| listId | [<code>GUID</code>](#GUID) | Cart list's ID. |

<a name="renameList"></a>

## renameList(listId, title) ⇒ <code>Promise.&lt;void&gt;</code>
Update cart name data by ID.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| listId | [<code>GUID</code>](#GUID) | Cart list's ID. |
| title | <code>string</code> | Cart name. |

<a name="revertModifications"></a>

## revertModifications() ⇒ <code>Promise.&lt;void&gt;</code>
Reverts user's cart modification.

**Kind**: global function  
<a name="duplicateItem"></a>

## duplicateItem(orderItemID) ⇒ [<code>Promise.&lt;ActivityCreateResponseModel&gt;</code>](#ActivityCreateResponseModel)
Duplicates the cart item.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;ActivityCreateResponseModel&gt;</code>](#ActivityCreateResponseModel) - Returns the result of the activity creation.  

| Param | Type | Description |
| --- | --- | --- |
| orderItemID | [<code>GUID</code>](#GUID) | The unique ID of the cart item. |

<a name="duplicateList"></a>

## duplicateList(listId) ⇒ [<code>Promise.&lt;ActivityCreateResponseModel&gt;</code>](#ActivityCreateResponseModel)
Duplicates cart list by ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;ActivityCreateResponseModel&gt;</code>](#ActivityCreateResponseModel) - Returns the result of the activity creation.  

| Param | Type | Description |
| --- | --- | --- |
| listId | [<code>GUID</code>](#GUID) | Cart list's ID. |

<a name="MailingServicesModel"></a>

## MailingServicesModel
Gets collection of delivery services

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| MailingServices | [<code>Array.&lt;DeliveryServicesModel&gt;</code>](#DeliveryServicesModel) | Collection of delivery services |

<a name="FilesTypeModel"></a>

## FilesTypeModel
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| MimeType | <code>string</code> | The MIME type of the file. |
| Path | <code>string</code> | The path to the file. |

<a name="FileRepositoriesDetails"></a>

## FileRepositoriesDetails
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Files | [<code>Array.&lt;FilesTypeModel&gt;</code>](#FilesTypeModel) | The array of files belonging to the repository. |
| ID | [<code>GUID</code>](#GUID) | The unique identifier of the repository. |
| Name | <code>string</code> | The name of the repository. |

<a name="CartItemModelArray"></a>

## CartItemModelArray : [<code>Array.&lt;CartItemModel&gt;</code>](#CartItemModel)
The wish list information

**Kind**: global typedef  
<a name="CartItemValidationModelArray"></a>

## CartItemValidationModelArray : [<code>Array.&lt;CartItemValidationModel&gt;</code>](#CartItemValidationModel)
Collection of CartItemValidationModel

**Kind**: global typedef  
<a name="CartListModelArray"></a>

## CartListModelArray : [<code>Array.&lt;CartListModel&gt;</code>](#CartListModel)
A collection of the cart list items.

**Kind**: global typedef  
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

