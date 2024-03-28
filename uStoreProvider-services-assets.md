## Classes

<dl>
<dt><a href="#Assets">Assets</a></dt>
<dd><p>Represent the assets logic in the system</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#GUID">GUID</a> : <code>string</code></dt>
<dd><p>globally unique identifier</p>
</dd>
<dt><a href="#AssetListItemResponseModel">AssetListItemResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides graphic asset DTO.</p>
</dd>
<dt><a href="#AssetResponseModel">AssetResponseModel</a> : <code>Object</code></dt>
<dd><p>Provides graphic asset DTO.</p>
</dd>
</dl>

<a name="Assets"></a>

## Assets
Represent the assets logic in the system

**Kind**: global class  

* [Assets](#Assets)
    * [.getAssets(propertyID)](#Assets+getAssets) ⇒ [<code>Array.&lt;AssetListItemResponseModel&gt;</code>](#AssetListItemResponseModel)
    * [.getAsset(assetID)](#Assets+getAsset) ⇒ [<code>AssetResponseModel</code>](#AssetResponseModel)
    * [.deleteAsset(assetID)](#Assets+deleteAsset) ⇒ <code>string</code>
    * [.uploadAsset(propertyID, data, replaceIfExists)](#Assets+uploadAsset) ⇒ [<code>AssetListItemResponseModel</code>](#AssetListItemResponseModel)

<a name="Assets+getAssets"></a>

### assets.getAssets(propertyID) ⇒ [<code>Array.&lt;AssetListItemResponseModel&gt;</code>](#AssetListItemResponseModel)
Set *state.assets* with the requested model as [AssetListItemResponseModel](#AssetListItemResponseModel)

**Kind**: instance method of [<code>Assets</code>](#Assets)  
**Returns**: [<code>Array.&lt;AssetListItemResponseModel&gt;</code>](#AssetListItemResponseModel) - Returns collection of the assets.  

| Param | Type | Description |
| --- | --- | --- |
| propertyID | <code>string</code> | Graphic dial ID |

<a name="Assets+getAsset"></a>

### assets.getAsset(assetID) ⇒ [<code>AssetResponseModel</code>](#AssetResponseModel)
Set *state.selectedAsset* with the requested assets model as [AssetResponseModel](#AssetResponseModel)

**Kind**: instance method of [<code>Assets</code>](#Assets)  
**Returns**: [<code>AssetResponseModel</code>](#AssetResponseModel) - Returns graphic assets detailed info.  

| Param | Type | Description |
| --- | --- | --- |
| assetID | <code>string</code> | Graphic asset ID. |

<a name="Assets+deleteAsset"></a>

### assets.deleteAsset(assetID) ⇒ <code>string</code>
Filters the list of assets, removing the asset with the specified identifier.

**Kind**: instance method of [<code>Assets</code>](#Assets)  
**Returns**: <code>string</code> - Returns deleted graphic asset ID.  

| Param | Type | Description |
| --- | --- | --- |
| assetID | <code>string</code> | Graphic asset ID. |

<a name="Assets+uploadAsset"></a>

### assets.uploadAsset(propertyID, data, replaceIfExists) ⇒ [<code>AssetListItemResponseModel</code>](#AssetListItemResponseModel)
Updates *state.assets* collection with the new graphic asset model as [AssetListItemResponseModel2](AssetListItemResponseModel2)

**Kind**: instance method of [<code>Assets</code>](#Assets)  
**Returns**: [<code>AssetListItemResponseModel</code>](#AssetListItemResponseModel) - Returns uploaded asset.  

| Param | Type | Description |
| --- | --- | --- |
| propertyID | <code>string</code> | Graphic dial ID |
| data | <code>File</code> | File to upload |
| replaceIfExists | <code>boolean</code> | Show if asset should be replaced |

<a name="GUID"></a>

## GUID : <code>string</code>
globally unique identifier

**Kind**: global typedef  
<a name="AssetListItemResponseModel"></a>

## AssetListItemResponseModel : <code>Object</code>
Provides graphic asset DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ThumbnailUrl | <code>string</code> | Graphic asset thumbnail URL. |
| AssetID | <code>string</code> | Graphic asset ID. |
| DisplayName | <code>string</code> | Graphic asset name. |
| IsUploaded | <code>boolean</code> | Flag that use to distinguish user uploaded asset from PE asset. |
| FileName | <code>string</code> | Graphic asset name with extension. |
| ModificationDate | <code>Date</code> | Graphic asset modification date. |

<a name="AssetResponseModel"></a>

## AssetResponseModel : <code>Object</code>
Provides graphic asset DTO.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| AssetID | <code>string</code> | Graphic asset ID. |
| DisplayName | <code>string</code> | Graphic asset name. |
| IsUploaded | <code>boolean</code> | Flag that use to distinguish user uploaded asset from PE asset. |
| FileName | <code>string</code> | Graphic asset name with extension. |
| Url | <code>string</code> | Graphic asset URL to the original content. |
| ThumbnailUrl | <code>string</code> | Graphic asset thumbnail URL. |
| Width | <code>number</code> | Graphic asset width in pixels. |
| Height | <code>number</code> | Graphic asset height in pixels. |
| SizeKB | <code>number</code> | Graphic asset size in kilobyte. |

