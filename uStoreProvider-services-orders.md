## Classes

<dl>
<dt><a href="#Orders">Orders</a></dt>
<dd><p>Represent the orders logic and API in the system</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#CartIndicatorModel">CartIndicatorModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the cart items count.</p>
</dd>
<dt><a href="#UserOrdersSummaryModel">UserOrdersSummaryModel</a> : <code>Object</code></dt>
<dd><p>Provides a user&#39;s summary of orders.</p>
</dd>
</dl>

<a name="Orders"></a>

## Orders
Represent the orders logic and API in the system

**Kind**: global class  

* [Orders](#Orders)
    * [.loadUserOrdersSummary()](#Orders+loadUserOrdersSummary) ⇒ [<code>UserOrdersSummaryModel</code>](#UserOrdersSummaryModel) \| <code>null</code>
    * [.loadCartItemsCount()](#Orders+loadCartItemsCount) ⇒ [<code>CartIndicatorModel</code>](#CartIndicatorModel)

<a name="Orders+loadUserOrdersSummary"></a>

### orders.loadUserOrdersSummary() ⇒ [<code>UserOrdersSummaryModel</code>](#UserOrdersSummaryModel) \| <code>null</code>
Set **state.userOrdersSummary** with the summary of the orders of the currently logged in user.

**Kind**: instance method of [<code>Orders</code>](#Orders)  
**Returns**: [<code>UserOrdersSummaryModel</code>](#UserOrdersSummaryModel) \| <code>null</code> - - if the store require order approval then the summary else null  
<a name="Orders+loadCartItemsCount"></a>

### orders.loadCartItemsCount() ⇒ [<code>CartIndicatorModel</code>](#CartIndicatorModel)
Set **state.cartItemsCount** information about the cart items count.

**Kind**: instance method of [<code>Orders</code>](#Orders)  
**Returns**: [<code>CartIndicatorModel</code>](#CartIndicatorModel) - Returns the cart items count.  
<a name="CartIndicatorModel"></a>

## CartIndicatorModel : <code>Object</code>
Provides information about the cart items count.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ItemsCount | <code>number</code> | The total number of items in the cart. |

<a name="UserOrdersSummaryModel"></a>

## UserOrdersSummaryModel : <code>Object</code>
Provides a user's summary of orders.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| RejectedOrderCount | <code>number</code> | The number of rejected orders of the user. |
| PendingApprovalOrderCount | <code>number</code> | The number of orders pending for approval by the user. |

