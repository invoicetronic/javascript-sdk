# invoicetronicSdk.CompanyApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**companyGet**](CompanyApi.md#companyGet) | **GET** /company | List companies
[**companyIdDelete**](CompanyApi.md#companyIdDelete) | **DELETE** /company/{id} | Delete a company
[**companyIdGet**](CompanyApi.md#companyIdGet) | **GET** /company/{id} | Get a company by id
[**companyPost**](CompanyApi.md#companyPost) | **POST** /company | Add a company
[**companyPut**](CompanyApi.md#companyPut) | **PUT** /company | Update a company
[**companyVatGet**](CompanyApi.md#companyVatGet) | **GET** /company/{vat} | Get a company by vat number



## companyGet

> [Company] companyGet(opts)

List companies

Retrieve a paginated list of companies. Results can be filtered by free-text search (&#x60;q&#x60;) across name, VAT number, and fiscal code.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;. 

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let opts = {
  'page': 1, // Number | Page number.
  'pageSize': 100, // Number | Items per page. Cannot be greater than 200.
  'sort': "sort_example", // String | Sort by field. Prefix with '-' for descending order.
  'q': "q_example" // String | Full-text search across committente, prestatore, identifier, and file name.
};
apiInstance.companyGet(opts).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **Number**| Page number. | [optional] [default to 1]
 **pageSize** | **Number**| Items per page. Cannot be greater than 200. | [optional] [default to 100]
 **sort** | **String**| Sort by field. Prefix with &#39;-&#39; for descending order. | [optional] 
 **q** | **String**| Full-text search across committente, prestatore, identifier, and file name. | [optional] 

### Return type

[**[Company]**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## companyIdDelete

> Company companyIdDelete(id, opts)

Delete a company

Delete a company by its internal id.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;.   **Warning:** Deleting a company will permanently remove all associated data, including sent invoices, received invoices, invoice updates from SDI, logs, and webhooks.  If the company has any linked invoices, you must explicitly confirm deletion by adding &#x60;?force&#x3D;true&#x60; to the request. Without this parameter, the API will return &#x60;409 Conflict&#x60; with details about the linked data.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let id = 56; // Number | Item id
let opts = {
  'force': false // Boolean | Force delete including all related data.
};
apiInstance.companyIdDelete(id, opts).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Number**| Item id | 
 **force** | **Boolean**| Force delete including all related data. | [optional] [default to false]

### Return type

[**Company**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## companyIdGet

> Company companyIdGet(id)

Get a company by id

Retrieve a company by its internal id.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;. 

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let id = 56; // Number | Item id
apiInstance.companyIdGet(id).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Number**| Item id | 

### Return type

[**Company**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## companyPost

> Company companyPost(company)

Add a company

Add a new company.  When the company is already registered on the platform, the request fails with &#x60;400 Bad Request&#x60; and a problem details body whose &#x60;code&#x60; member is &#x60;company_already_registered&#x60;. Branch on &#x60;code&#x60;, not on &#x60;detail&#x60;, which is localized according to the &#x60;Accept-Language&#x60; header.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;. 

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let company = new invoicetronicSdk.Company(); // Company | 
apiInstance.companyPost(company).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **company** | [**Company**](Company.md)|  | 

### Return type

[**Company**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


## companyPut

> Company companyPut(company)

Update a company

Update an existing company.  Changing &#x60;vat&#x60; or &#x60;fiscal_code&#x60; to a value already registered on the platform fails with &#x60;400 Bad Request&#x60; and &#x60;code&#x60; &#x3D; &#x60;company_already_registered&#x60;.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;. 

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let company = new invoicetronicSdk.Company(); // Company | 
apiInstance.companyPut(company).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **company** | [**Company**](Company.md)|  | 

### Return type

[**Company**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


## companyVatGet

> Company companyVatGet(vat)

Get a company by vat number

Retrieve a company by its VAT number.  **Companies** are the entities that send and receive invoices. They are automatically created from invoice data when invoices are sent or received.  A company&#39;s &#x60;vat&#x60; and &#x60;fiscal_code&#x60; are unique platform-wide, not just within your account: incoming invoices are routed to their owner by VAT number, or by fiscal code when the invoice has none, so a company belongs to one account at a time. Registering a company that is already active under another account is therefore not possible, and that account is not disclosed to you. Moving a company to your account is a transfer: contact support with the company&#39;s written authorization.  Entities that only have a fiscal code, such as non-profit associations and parishes, are registered with &#x60;fiscal_code&#x60; alone and no &#x60;vat&#x60;. When &#x60;fiscal_code&#x60; is omitted it is derived from &#x60;vat&#x60;. 

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.CompanyApi();
let vat = "vat_example"; // String | 
apiInstance.companyVatGet(vat).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vat** | **String**|  | 

### Return type

[**Company**](Company.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

