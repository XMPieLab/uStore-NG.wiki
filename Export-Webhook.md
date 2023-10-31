# Overview
This document describes the Cart Export webhook sample application, and explains how to configure the Cart Export webhook in uStore. 
The Cart Export webhook provides customers with the ability to export cart item information to an external service for additional processing (backup, analysis, integration with third systems, etc.). The uStore Connect Enterprise store uses the Cart Export webhook to get a URL to the custom checkout page.   

The following diagram shows the Cart Export webhook flow:  

![](https://github.com/XMPieLab/uStore-NG/blob/master/wiki-images/ExportWebhook.png)

# HTTP request to the webhook

uStore sends data to the webhook in JSON format and uses the URL from store setup, in the body of the HTTP POST request. 
The request should have the following headers: 
* **Content-Type:** application/json 
* **X-Signature:** hashing of the request body (the body needs to be hashed with the signatureKey using SHA-512 algorithm)  
 
uStore hashes the body of the request and sends it in the X-Signature header, and expects the webhook to do the same for the body of the response.  
The hashing is done with the signatureKey using SHA-512 algorithm.

## Request body
