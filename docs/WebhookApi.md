# invoicetronicSdk.WebhookApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**webhookGet**](WebhookApi.md#webhookGet) | **GET** /webhook | List webhooks
[**webhookIdDelete**](WebhookApi.md#webhookIdDelete) | **DELETE** /webhook/{id} | Delete a webhook by id
[**webhookIdGet**](WebhookApi.md#webhookIdGet) | **GET** /webhook/{id} | Get a webhook by id
[**webhookPost**](WebhookApi.md#webhookPost) | **POST** /webhook | Add a webhook
[**webhookPut**](WebhookApi.md#webhookPut) | **PUT** /webhook | Update a webhook
[**webhookhistoryGet**](WebhookApi.md#webhookhistoryGet) | **GET** /webhookhistory | List webhook history items
[**webhookhistoryIdGet**](WebhookApi.md#webhookhistoryIdGet) | **GET** /webhookhistory/{id} | Get a webhook history item by id



## webhookGet

> [WebHook] webhookGet(opts)

List webhooks

Retrieve a paginated list of webhooks. Results can be filtered by company, description, enabled status, events, and URL.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let opts = {
  'companyId': 56, // Number | Company id
  'page': 1, // Number | Page number.
  'pageSize': 100, // Number | Items per page. Cannot be greater than 200.
  'sort': "sort_example", // String | Sort by field. Prefix with '-' for descending order.
  'description': "description_example", // String | 
  'enabled': true, // Boolean | 
  'events': "events_example", // String | 
  'url': "url_example" // String | 
};
apiInstance.webhookGet(opts).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **companyId** | **Number**| Company id | [optional] 
 **page** | **Number**| Page number. | [optional] [default to 1]
 **pageSize** | **Number**| Items per page. Cannot be greater than 200. | [optional] [default to 100]
 **sort** | **String**| Sort by field. Prefix with &#39;-&#39; for descending order. | [optional] 
 **description** | **String**|  | [optional] 
 **enabled** | **Boolean**|  | [optional] 
 **events** | **String**|  | [optional] 
 **url** | **String**|  | [optional] 

### Return type

[**[WebHook]**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## webhookIdDelete

> WebHook webhookIdDelete(id)

Delete a webhook by id

Delete a webhook subscription by its internal id.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let id = 56; // Number | Item id
apiInstance.webhookIdDelete(id).then((data) => {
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

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## webhookIdGet

> WebHook webhookIdGet(id)

Get a webhook by id

Retrieve a webhook by its internal id.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let id = 56; // Number | Item id
apiInstance.webhookIdGet(id).then((data) => {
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

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## webhookPost

> WebHook webhookPost(webHook)

Add a webhook

Create a new webhook subscription.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let webHook = new invoicetronicSdk.WebHook(); // WebHook | 
apiInstance.webhookPost(webHook).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webHook** | [**WebHook**](WebHook.md)|  | 

### Return type

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


## webhookPut

> WebHook webhookPut(webHook)

Update a webhook

Update an existing webhook subscription.  **Webhooks** allow you to receive notifications to an external service when specific events occur, such as invoice creation or status updates. You can subscribe to specific events and receive a notification when they occur.  You can also manage webhooks via the [Dashboard](https://dashboard.invoicetronic.com).  Failed deliveries (any non-2xx response except &#x60;410 Gone&#x60;, or a network error or timeout) are retried up to 7 times, about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours and 24 hours after the previous attempt: 8 attempts over about 45 hours. Delivery is therefore *at least once*: use the event &#x60;Id&#x60; in the payload (webhook payloads are PascalCase) to discard duplicates. Each request carries an &#x60;Invoicetronic-Delivery-Attempt&#x60; header with the attempt number. Responding with &#x60;410 Gone&#x60; disables the webhook and stops the retries.  A webhook that fails continuously for 7 days (no successful delivery in between) is automatically disabled (&#x60;enabled&#x60; set to &#x60;false&#x60;) and the account owner is notified by email. To resume deliveries, set &#x60;enabled&#x60; back to &#x60;true&#x60; from the Dashboard or via &#x60;PATCH /webhook/{id}&#x60;.  For more information, see the **[Webhooks documentation page](https://invoicetronic.com/en/docs/webhooks/)**.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let webHook = new invoicetronicSdk.WebHook(); // WebHook | 
apiInstance.webhookPut(webHook).then((data) => {
  console.log('API called successfully. Returned data: ' + data);
}, (error) => {
  console.error(error);
});

```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webHook** | [**WebHook**](WebHook.md)|  | 

### Return type

[**WebHook**](WebHook.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json


## webhookhistoryGet

> [WebHookHistory] webhookhistoryGet(opts)

List webhook history items

Webhook history items are stored in the database and can be accessed via the API. They are preserved for 15 days in both the live and sandbox environments.  Each delivery attempt is recorded as a separate item: retries of the same event share the same &#x60;event_id&#x60; and have an increasing &#x60;attempt&#x60; number.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let opts = {
  'page': 1, // Number | Page number.
  'pageSize': 100, // Number | Items per page. Cannot be greater than 200.
  'sort': "sort_example", // String | Sort by field. Prefix with '-' for descending order.
  'webhookId': 56 // Number | WebHook id
};
apiInstance.webhookhistoryGet(opts).then((data) => {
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
 **webhookId** | **Number**| WebHook id | [optional] 

### Return type

[**[WebHookHistory]**](WebHookHistory.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json


## webhookhistoryIdGet

> WebHookHistory webhookhistoryIdGet(id)

Get a webhook history item by id

Webhook history items are stored in the database and can be accessed via the API. They are preserved for 15 days in both the live and sandbox environments.  Each delivery attempt is recorded as a separate item: retries of the same event share the same &#x60;event_id&#x60; and have an increasing &#x60;attempt&#x60; number.

### Example

```javascript
import invoicetronicSdk from '@invoicetronic/js-sdk';
let defaultClient = invoicetronicSdk.ApiClient.instance;
// Configure HTTP basic authorization: Basic
let Basic = defaultClient.authentications['Basic'];
Basic.username = 'YOUR USERNAME';
Basic.password = 'YOUR PASSWORD';

let apiInstance = new invoicetronicSdk.WebhookApi();
let id = 56; // Number | Item id
apiInstance.webhookhistoryIdGet(id).then((data) => {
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

[**WebHookHistory**](WebHookHistory.md)

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

