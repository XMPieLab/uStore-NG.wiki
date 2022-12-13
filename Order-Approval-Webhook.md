# Approval Process Webhook

uStore provides out-of-the-box order approval methods, which are suitable for specific order approval use cases.
When the required order approval cannot be fulfilled by the available methods, you can integrate an external service using the approval process webhook.
The webhook gets the order data and returns the required approval group for the submitted order.


Read more:  
[Setting up an order approval process in uStore](https://help.xmpie.com/uStore/Latest/Help/en/index.htm#t=StoreSetup%2FSetting_Up_an_Order_Approval_Process_for_a_Store.htm)  
////[Order approval sample application](https://downloads.xmpie.net/uStore/uStore15.1_SDK-IOHGRES/SDK/SampleExternalServiceAPI.zip)    
[Order approval webhook sample application documentation](https://downloads.xmpie.net/uStore/uStore15.1_SDK-IOHGRES/SDK/Tax%20Webhok%20Sample%20Application.pdf)////

The following activity diagram shows uStore's communication with the approval process webhook.  

![](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/OrderApprovalDiagram.png)

## HTTP request to the webhook
uStore sends data to the webhook from the stored procedure in JSON format, in the body of the HTTP POST request.  
The request should have the following headers:
* **Content-Type**: application/json
* **X-Signature**: hashing of the request body (the body needs to be hashed with the **signatureKey **using **SHA-512** algorithm).

## HTTP response from the webhook
The webhook returns data with ApprovalGroupId and IsApprovalNeeded flag in JSON format.  
The response should have the following headers:
* **Content-Type**: application/json
* **X-Signature**: hashing of the response body (the body needs to be hashed with the **signatureKey **using **SHA-512** algorithm)

**Description of a response body**  
```
{
    "ApprovalGroupId": number,
    "IsApprovalNeeded": boolean
}
```

**Example of a response body**
```
{
    "ApprovalGroupId": 10065,
    "IsApprovalNeeded": true
}
```

## Error handling
Error messages can be propagated from the approval process service or the webhook back to uStore. You should return in the response a status code **400 (BadRequest)** and pass the error message in the body as follows:
```
{ 
    "message": "...error message text..." 
}
```

## Hashing the body
uStore hashes the body of the request and sends it in the **X-Signature** header, and expects the webhook to do the same for the body of the response.  
The hashing is done with the **signatureKey** using **SHA-512** algorithm.


