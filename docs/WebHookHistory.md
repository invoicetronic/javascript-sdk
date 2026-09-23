# invoicetronicSdk.WebHookHistory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Number** | Unique identifier. For POST requests, leave it at &#x60;0&#x60; — the server will assign one automatically. For PUT requests, set it to the id of the record you want to update. | [optional] 
**created** | **Date** | Creation date. It is set automatically. | [optional] [readonly] 
**version** | **Number** | Row version, for optimistic concurrency. It is set automatically. | [optional] [readonly] 
**webHookId** | **Number** | Webhook id. | [optional] 
**userId** | **Number** | User id. | [optional] 
**event** | **String** | Event name. | [optional] 
**eventId** | **Number** | Id of the event that triggered the delivery. It matches the &#x60;id&#x60; field of the webhook payload, so all the attempts made for the same event share it. Null for deliveries recorded before retries were introduced. | [optional] 
**attempt** | **Number** | Delivery attempt number, starting at 1. Failed deliveries (any non-2xx response except 410, or a network error) are retried with increasing delays; each retry is recorded as a separate history item. | [optional] 
**statusCode** | **Number** | HTTP status code returned by the webhook endpoint. A value of 0 means the request could not be completed due to a network error (e.g., DNS resolution failure, connection refused, or timeout). This typically indicates that the endpoint URL is misconfigured or no longer exists. | [optional] 
**error** | **String** | Error description, if any. Null when the delivery is successful (2xx). Contains the exception message for network errors (status code 0) or the response body for non-2xx HTTP responses. | [optional] 
**dateTime** | **Date** | Date and time of the request. | [optional] 
**success** | **Boolean** | Whether the request was successful. | [optional] [readonly] 


