# invoicetronicSdk.StatusApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**statusGet**](StatusApi.md#statusGet) | **GET** /status | Account status



## statusGet

> Status statusGet()

Account status

Retrieve the number of operations (invoices + validations) and signatures left on your account.  When &#x60;signature_left&#x60; is 0, you will receive a &#x60;403 Forbidden&#x60; response when trying to sign an invoice. Likewise, if &#x60;operation_left&#x60; is 0, you will receive a &#x60;403 Forbidden&#x60; response when storing or validating an invoice, or when retrieving incoming invoices. Webhooks can still be created and updated, but no notification is delivered until operations are available again.  These responses carry a problem details body whose &#x60;code&#x60; member tells them apart from other &#x60;403 Forbidden&#x60; responses: &#x60;usage_limit_exceeded&#x60; when you are out of operations, &#x60;signature_limit_exceeded&#x60; when you are out of signatures. Branch on &#x60;code&#x60;, not on &#x60;detail&#x60;, which is localized according to the &#x60;Accept-Language&#x60; header.  You can also check your account status from the [Dashboard](https://dashboard.invoicetronic.com), where you can purchase additional operations and/or signatures.  **Please note** that these values are not enforced if you are on the [Sandbox](https://invoicetronic.com/en/docs/sandbox/).

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.StatusApi();
apiInstance.statusGet().then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Status**](Status.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

