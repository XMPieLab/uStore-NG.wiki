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

