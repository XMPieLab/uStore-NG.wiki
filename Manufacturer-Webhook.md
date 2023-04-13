# Manufacturer Webhook

**This page is currently under construction**

uStore provides the default manufacturer allocation option, by which the manufacturer is set on product level, so all order items of the same product are assigned to the same manufacturer. 
If you wish to set a specific manufacturer for each item in the shopping cart, you can use an external service (manufacturer webhook).
The webhook gets the order data and returns the manufacturer per order item.  

Read more:  
[Adding a manufacturer webhook in uStore](https://help.xmpie.com/uStore/Latest/Help/en/index.htm#t=Presets%2FAdding_a_Manufacturer_Webhook.htm)  
[Manufacturer webhook sample application](https://downloads.xmpie.net/uStore/uStore15.3_SDK-B82KT4/SDK/ManufacturerSampleAPI.zip)  
[Manufacturer webhook sample application documentation](https://downloads.xmpie.net/uStore/uStore15.3_SDK-B82KT4/SDK/Manufacturer%20Webhok%20Sample%20Application.pdf)  
  
The following activity diagram shows uStore's communication with the manufacturer webhook.  
  
![](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/Manufacturer_diagram.png)
  
## HTTP request to the webhook
uStore sends data to the webhook from the stored procedure in JSON format, in the body of the HTTP POST request.  
The request should have the following headers:  
* **Content-Type**: application/json
* **X-Signature**: hashing of the request body (the body needs to be hashed with the **signatureKey** using **SHA-512** algorithm)  

Optional headers:  
* **Accept-Language**: culture code of current culture, i.e. **en-US** or **fr-FR**.

## HTTP response from the webhook
The webhook returns data with the manufacturer per order item in JSON format.  
The response should have the following headers:
* **Content-Type**: application/json
* **X-Signature**: hashing of the response body (the body needs to be hashed with the **signatureKey** using **SHA-512** algorithm)

**Description of a response body**  
```
{
    "TotalTax": <number>,
    "Taxes": [
        {
            "Name": <string>,
            "DisplayName": <string>,
            "Percentage": <number>,
            "TaxID": <number>,
            "TaxAmount": <number>
        }
    ],
    "TaxItems": [
        {
            "OrderItemID": <number>,
            "OrderItemTaxes": [
                {
                    "TaxID": <number>,
                    "TaxAmount": <number>
                }
            ],
            "TaxAmount": <number>
        }
    ]
}
```
  
**Example of a response body**  
```
{
    "TotalTax": 6.550000,
    "Taxes": [
        {
            "Name": "UsTax",
            "DisplayName": "Display_UsTax",
            "Percentage": 50.0,
            "TaxID": 10001,
            "TaxAmount": 5.275000
        },
        {
            "Name": "TaxWebhookTG",
            "DisplayName": "Display_TaxWebhookTG",
            "Percentage": 50.0,
            "TaxID": 10002,
            "TaxAmount": 1.275000
        }
    ],
    "TaxItems": [
        {
            "OrderItemID": 22600,
            "OrderItemTaxes": [
                {
                    "TaxID": 10001,
                    "TaxAmount": 5.275000
                }
            ],
            "TaxAmount": 5.275000
        },
        {
            "OrderItemID": 22601,
            "OrderItemTaxes": [
                {
                    "TaxID": 10002,
                    "TaxAmount": 1.275000
                }
            ],
            "TaxAmount": 1.275000
        }
    ]
}
```

## Error handling
Error messages can be propagated from the webhook back to uStore.  
You should return in the response a status code **400 (BadRequest)** and pass the error message in the body as follows:  
```
{ 
    "message": "...error message text..." 
} 
```  
The language of the error message may depend on the culture code from the **Accept-Language** header of the webhook HTTP request.

## Hashing the body
uStore hashes the body of the request and sends it in the **X-Signature** header, and expects the webhook to do the same for the body of the response.  
The hashing is done with the **signatureKey** using **SHA-512** algorithm.
