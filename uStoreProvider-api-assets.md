## Functions

<dl>
<dt><a href="#getAssets">getAssets(propertyID)</a> ⇒ <code><a href="#AssetListItemResponseModelArray">Promise.&lt;AssetListItemResponseModelArray&gt;</a></code></dt>
<dd><p>Gets collection of the graphic assets by dial ID.</p>
</dd>
<dt><a href="#getAsset">getAsset(assetID)</a> ⇒ <code><a href="#AssetResponseModel">Promise.&lt;AssetResponseModel&gt;</a></code></dt>
<dd><p>Gets graphic asset detailed data by asset ID.</p>
</dd>
<dt><a href="#deleteAsset">deleteAsset(assetID)</a> ⇒ <code>string</code></dt>
<dd><p>Deletes uploaded graphic asset by ID.</p>
</dd>
<dt><a href="#uploadAsset">uploadAsset(propertyID, data, replaceIfExists)</a> ⇒ <code><a href="#AssetListItemResponseModel">AssetListItemResponseModel</a></code></dt>
<dd><p>Uploads graphic asset.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#AssetListItemResponseModelArray">AssetListItemResponseModelArray</a> : <code><a href="#AssetListItemResponseModel">Array.&lt;AssetListItemResponseModel&gt;</a></code></dt>
<dd><p>Collection of the assets.</p>
</dd>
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

<a name="getAssets"></a>

## getAssets(propertyID) ⇒ [<code>Promise.&lt;AssetListItemResponseModelArray&gt;</code>](#AssetListItemResponseModelArray)
Gets collection of the graphic assets by dial ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;AssetListItemResponseModelArray&gt;</code>](#AssetListItemResponseModelArray) - Returns collection of the assets.  

| Param | Type | Description |
| --- | --- | --- |
| propertyID | [<code>GUID</code>](#GUID) | Graphic dial ID |

<a name="getAsset"></a>

## getAsset(assetID) ⇒ [<code>Promise.&lt;AssetResponseModel&gt;</code>](#AssetResponseModel)
Gets graphic asset detailed data by asset ID.

**Kind**: global function  
**Returns**: [<code>Promise.&lt;AssetResponseModel&gt;</code>](#AssetResponseModel) - Returns graphic assets detailed info.  

| Param | Type | Description |
| --- | --- | --- |
| assetID | <code>string</code> | Graphic asset ID. |

<a name="deleteAsset"></a>

## deleteAsset(assetID) ⇒ <code>string</code>
Deletes uploaded graphic asset by ID.

**Kind**: global function  
**Returns**: <code>string</code> - Returns deleted graphic asset ID.  

| Param | Type | Description |
| --- | --- | --- |
| assetID | [<code>GUID</code>](#GUID) | Graphic asset ID. |

<a name="uploadAsset"></a>

## uploadAsset(propertyID, data, replaceIfExists) ⇒ [<code>AssetListItemResponseModel</code>](#AssetListItemResponseModel)
Uploads graphic asset.

**Kind**: global function  
**Returns**: [<code>AssetListItemResponseModel</code>](#AssetListItemResponseModel) - Returns uploaded asset.  

| Param | Type | Description |
| --- | --- | --- |
| propertyID | [<code>GUID</code>](#GUID) | Graphic dial ID |
| data | <code>File</code> | File to upload |
| replaceIfExists | <code>boolean</code> | When value 'true' and dial has asset with the same name the asset should be replaced by uploaded file |

<a name="AssetListItemResponseModelArray"></a>

## AssetListItemResponseModelArray : [<code>Array.&lt;AssetListItemResponseModel&gt;</code>](#AssetListItemResponseModel)
Collection of the assets.

**Kind**: global typedef  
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

