# Approval Process Webhook

The following activity diagram shows uStore's communication with the approval process webhook.  

![](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/ApprovalProcess.png)

## HTTP request to the webhook
uStore sends data to the webhook from the stored procedure in JSON format, in the body of the HTTP POST request.  
The request should have the following headers:
* **Content-Type**: application/json
* **X-Signature**: hashing of the request body (the body needs to be hashed with the **signatureKey **using **SHA-512** algorithm).





