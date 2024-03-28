## Functions

<dl>
<dt><a href="#getTopCategories">getTopCategories(pageNumber, pageSize)</a> ⇒ <code><a href="#CategoryModelArray">Promise.&lt;CategoryModelArray&gt;</a></code></dt>
<dd><p>Gets the top level product categories of a store, using pagination. Categories that do not contain online products on any level are filtered out.</p>
</dd>
<dt><a href="#getSubCategories">getSubCategories(categoryID, pageNumber, pageSize)</a> ⇒ <code><a href="#CategoryListModel">Promise.&lt;CategoryListModel&gt;</a></code></dt>
<dd><p>Gets the sub-categories of a specific product category, using pagination. Categories that do not contain online products on any level are filtered out.</p>
</dd>
<dt><a href="#getCategoryIDByFriendlyID">getCategoryIDByFriendlyID(categoryFriendlyID)</a> ⇒ <code><a href="#GUID">Promise.&lt;GUID&gt;</a></code></dt>
<dd><p>Gets the category&#39;s unique ID by its friendly ID.</p>
</dd>
<dt><a href="#getCategory">getCategory(categoryID)</a> ⇒ <code><a href="#CategoryExtendedModel">Promise.&lt;CategoryExtendedModel&gt;</a></code></dt>
<dd><p>Gets the category by its unique ID.</p>
</dd>
<dt><a href="#getCategoryTree">getCategoryTree(depth)</a> ⇒ <code><a href="#CategoryTreeModel">Promise.&lt;CategoryTreeModel&gt;</a></code></dt>
<dd><p>Gets the tree of product categories of a store.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#CategoryModelArray">CategoryModelArray</a> : <code><a href="#CategoryModel">Array.&lt;CategoryModel&gt;</a></code></dt>
<dd><p>A list of product categories.</p>
</dd>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#CategoryModel">CategoryModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a category of products.</p>
</dd>
<dt><a href="#CategoryListModel">CategoryListModel</a> : <code>Object</code></dt>
<dd><p>Provides a list of product categories according to the pagination.</p>
</dd>
<dt><a href="#SeoConfigurationModel">SeoConfigurationModel</a> : <code>Object</code></dt>
<dd><p>Provides information about the SEO configuration of a category or product.</p>
</dd>
<dt><a href="#CategoryExtendedModel">CategoryExtendedModel</a> : <code>Object</code></dt>
<dd><p>Provides information about a category, including additional data such as SEO configuration.</p>
</dd>
<dt><a href="#CategoryTreeNodeModel">CategoryTreeNodeModel</a> : <code>Object</code></dt>
<dd><p>Node representation in a product category tree.</p>
</dd>
<dt><a href="#CategoryTreeModel">CategoryTreeModel</a> : <code>Object</code></dt>
<dd><p>Node representation in a product category tree.</p>
</dd>
</dl>

<a name="getTopCategories"></a>

## getTopCategories(pageNumber, pageSize) ⇒ [<code>Promise.&lt;CategoryModelArray&gt;</code>](#CategoryModelArray)
Gets the top level product categories of a store, using pagination. Categories that do not contain online products on any level are filtered out.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CategoryModelArray&gt;</code>](#CategoryModelArray) - Returns a list of product categories according the requested parameters.  

| Param | Type | Description |
| --- | --- | --- |
| pageNumber | <code>number</code> | The requested page number. |
| pageSize | <code>number</code> | The number of categories on a single page. The maximum is 200. |

<a name="getSubCategories"></a>

## getSubCategories(categoryID, pageNumber, pageSize) ⇒ [<code>Promise.&lt;CategoryListModel&gt;</code>](#CategoryListModel)
Gets the sub-categories of a specific product category, using pagination. Categories that do not contain online products on any level are filtered out.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CategoryListModel&gt;</code>](#CategoryListModel) - Returns a list of sub-categories according the requested parameters.  

| Param | Type | Description |
| --- | --- | --- |
| categoryID | [<code>GUID</code>](#GUID) | The unique ID of the parent category. |
| pageNumber | <code>number</code> | The requested page number. |
| pageSize | <code>number</code> | The number of categories on a single page. The maximum is 200. |

<a name="getCategoryIDByFriendlyID"></a>

## getCategoryIDByFriendlyID(categoryFriendlyID) ⇒ [<code>Promise.&lt;GUID&gt;</code>](#GUID)
Gets the category's unique ID by its friendly ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;GUID&gt;</code>](#GUID) - Returns a unique ID for the requested category.  

| Param | Type | Description |
| --- | --- | --- |
| categoryFriendlyID | <code>number</code> | The friendly ID of the category. |

<a name="getCategory"></a>

## getCategory(categoryID) ⇒ [<code>Promise.&lt;CategoryExtendedModel&gt;</code>](#CategoryExtendedModel)
Gets the category by its unique ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CategoryExtendedModel&gt;</code>](#CategoryExtendedModel) - Returns a category for the requested unique ID. Throws an exception if the requested category does not contain online products on any level.  

| Param | Type | Description |
| --- | --- | --- |
| categoryID | [<code>GUID</code>](#GUID) | The unique ID of the category. |

<a name="getCategoryTree"></a>

## getCategoryTree(depth) ⇒ [<code>Promise.&lt;CategoryTreeModel&gt;</code>](#CategoryTreeModel)
Gets the tree of product categories of a store.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;CategoryTreeModel&gt;</code>](#CategoryTreeModel) - Returns a tree of product categories according the requested parameters.  

| Param | Type | Description |
| --- | --- | --- |
| depth | <code>number</code> | The tree depth. |

<a name="CategoryModelArray"></a>

## CategoryModelArray : [<code>Array.&lt;CategoryModel&gt;</code>](#CategoryModel)
A list of product categories.

**Kind**: global typedef  
<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
<a name="CategoryModel"></a>

## CategoryModel : <code>Object</code>
Provides information about a category of products.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the category. |
| FriendlyID | <code>number</code> | The friendly ID of the category. |
| Name | <code>string</code> | The name of the category. |
| Description | <code>string</code> | The description of the category. |
| HasProducts | <code>boolean</code> | Indicates whether the category contains at least one online product. |
| HasSubCategories | <code>boolean</code> | Indicates whether the category contains at least one sub-category, of any level, that has an online product. |
| ImageUrl | <code>string</code> | The URL of the category image. |

<a name="CategoryListModel"></a>

## CategoryListModel : <code>Object</code>
Provides a list of product categories according to the pagination.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Categories | [<code>Array.&lt;CategoryModel&gt;</code>](#CategoryModel) | The list of the product categories according to the pagination. |
| Count | <code>number</code> | The total number of product categories without pagination. |

<a name="SeoConfigurationModel"></a>

## SeoConfigurationModel : <code>Object</code>
Provides information about the SEO configuration of a category or product.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Title | <code>string</code> | The title of a webpage. |
| Description | <code>string</code> | The description of a webpage. |

<a name="CategoryExtendedModel"></a>

## CategoryExtendedModel : <code>Object</code>
Provides information about a category, including additional data such as SEO configuration.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| SeoConfiguration | [<code>SeoConfigurationModel</code>](#SeoConfigurationModel) | The SEO configuration. |
| ID | [<code>GUID</code>](#GUID) | The unique ID of the category. |
| FriendlyID | <code>number</code> | The friendly ID of the category. |
| Name | <code>string</code> | The name of the category. |
| Description | <code>string</code> | The description of the category. |
| HasProducts | <code>boolean</code> | Indicates whether the category contains at least one online product. |
| HasSubCategories | <code>boolean</code> | Indicates whether the category contains at least one sub-category, of any level, that has an online product. |
| ImageUrl | <code>string</code> | The URL of the category image. |

<a name="CategoryTreeNodeModel"></a>

## CategoryTreeNodeModel : <code>Object</code>
Node representation in a product category tree.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Category | [<code>CategoryModel</code>](#CategoryModel) | The product category of the node. |
| SubCategories | [<code>Array.&lt;CategoryTreeNodeModel&gt;</code>](#CategoryTreeNodeModel) | The sub-categories (child nodes) of the node. |

<a name="CategoryTreeModel"></a>

## CategoryTreeModel : <code>Object</code>
Node representation in a product category tree.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Categories | [<code>CategoryTreeNodeModel</code>](#CategoryTreeNodeModel) | The list of top level (root) categories. |

