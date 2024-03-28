## Functions

<dl>
<dt><a href="#getActivities">getActivities(activitiesIDs)</a> ⇒ <code><a href="#ActivityModelArray">Promise.&lt;ActivityModelArray&gt;</a></code></dt>
<dd><p>Provides active tasks of the current user</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#ActivityModel">ActivityModel</a></dt>
<dd><p>Provides information about asynchronous activity.</p>
</dd>
<dt><a href="#ActivityModelArray">ActivityModelArray</a> : <code><a href="#ActivityModel">Array.&lt;ActivityModel&gt;</a></code></dt>
<dd><p>Collection of information about asynchronous activity.</p>
</dd>
</dl>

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

<a name="ActivityType"></a>

## ActivityType : <code>enum</code>
Enum values activity type

**Kind**: global enum  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| OrderItemDuplication | <code>number</code> | <code>1</code> | 
| KitOrderItemDupliction | <code>number</code> | <code>2</code> | 
| CartListDuplication | <code>number</code> | <code>3</code> | 
| OrderItemReordering | <code>number</code> | <code>4</code> | 
| KitOrderItemReordering | <code>number</code> | <code>5</code> | 
| OrderReordering | <code>number</code> | <code>6</code> | 

<a name="getActivities"></a>

## getActivities(activitiesIDs) ⇒ [<code>Promise.&lt;ActivityModelArray&gt;</code>](#ActivityModelArray)
Provides active tasks of the current user

**Kind**: global function  
**Returns**: [<code>Promise.&lt;ActivityModelArray&gt;</code>](#ActivityModelArray) - Returns a collection of information about asynchronous activity.  

| Param | Type | Description |
| --- | --- | --- |
| activitiesIDs | <code>Array.&lt;GUID&gt;</code> | Collection of globally unique identifier |

<a name="ActivityModel"></a>

## ActivityModel
Provides information about asynchronous activity.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ActivityID | <code>GUID</code> | The unique ID of the activity |
| Status | [<code>ActivityStatus</code>](#ActivityStatus) | The status of the activity |
| Type | [<code>ActivityType</code>](#ActivityType) | Activity type |
| Name | <code>string</code> | The name of the activity |
| Total | <code>number</code> | The total number of sub-items of the activity |
| Progress | <code>number</code> | Activity progress |
| Output | <code>null</code> | The output of the activity |

<a name="ActivityModelArray"></a>

## ActivityModelArray : [<code>Array.&lt;ActivityModel&gt;</code>](#ActivityModel)
Collection of information about asynchronous activity.

**Kind**: global typedef  
