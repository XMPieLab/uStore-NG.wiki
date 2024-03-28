## Classes

<dl>
<dt><a href="#Categories">Categories</a></dt>
<dd><p>Represent the categories logic and API in the system</p>
</dd>
</dl>

## Typedefs

<dl>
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

<a name="Categories"></a>

## Categories
Represent the categories logic and API in the system

**Kind**: global class  

* [Categories](#Categories)
    * [.loadCategoriesTree([depth])](#Categories+loadCategoriesTree) ⇒ [<code>CategoryTreeModel</code>](#CategoryTreeModel)
    * [.loadSubCategories(categoryFriendlyID, [pageNumber], [pageSize])](#Categories+loadSubCategories) ⇒ [<code>Array.&lt;CategoryModel&gt;</code>](#CategoryModel)
    * [.loadCurrentCategory(categoryFriendlyID)](#Categories+loadCurrentCategory) ⇒ [<code>CategoryExtendedModel</code>](#CategoryExtendedModel)

<a name="Categories+loadCategoriesTree"></a>

### categories.loadCategoriesTree([depth]) ⇒ [<code>CategoryTreeModel</code>](#CategoryTreeModel)
Set **state.categories** with the first level categories group.

**Kind**: instance method of [<code>Categories</code>](#Categories)  
**Returns**: [<code>CategoryTreeModel</code>](#CategoryTreeModel) - - The tree of categories  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [depth] | <code>number</code> | <code>1</code> | Indicates the maximum depth of the tree to return. By default (1), returns root categories only. |

<a name="Categories+loadSubCategories"></a>

### categories.loadSubCategories(categoryFriendlyID, [pageNumber], [pageSize]) ⇒ [<code>Array.&lt;CategoryModel&gt;</code>](#CategoryModel)
Set **state.subCategories** with the sub-categories of the given category model as [CategoryModel](#CategoryModel) in the store, using paging.

**Kind**: instance method of [<code>Categories</code>](#Categories)  
**Returns**: [<code>Array.&lt;CategoryModel&gt;</code>](#CategoryModel) - Array of sub categories in a specific page  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| categoryFriendlyID | <code>string</code> |  | the category friendly ID |
| [pageNumber] | <code>number</code> | <code></code> | The 1-based number of the page. |
| [pageSize] | <code>number</code> | <code></code> | The amount of the categories in one page. |

<a name="Categories+loadCurrentCategory"></a>

### categories.loadCurrentCategory(categoryFriendlyID) ⇒ [<code>CategoryExtendedModel</code>](#CategoryExtendedModel)
Set state.currentCategory with the requested category by friendlyID using model [CategoryExtendedModel](#CategoryExtendedModel)

**Kind**: instance method of [<code>Categories</code>](#Categories)  
**Returns**: [<code>CategoryExtendedModel</code>](#CategoryExtendedModel) - - A category model  

| Param | Type | Description |
| --- | --- | --- |
| categoryFriendlyID | <code>string</code> | the category friendly ID |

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

