# invoicetronicSdk.Permissions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company** | **String** | Companies: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. | [optional] 
**send** | **String** | Outgoing invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also sends and validates invoices. | [optional] 
**receive** | **String** | Incoming invoices: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also deletes them. | [optional] 
**webhook** | **String** | Webhooks: &#x60;Read&#x60; lists and reads them, &#x60;Write&#x60; also creates, updates and deletes them. | [optional] 
**update** | **String** | SDI status updates of outgoing invoices. | [optional] 
**log** | **String** | Event log. | [optional] 
**webhookhistory** | **String** | Webhook delivery history. | [optional] 
**_export** | **String** | Invoice export. | [optional] 
**status** | **String** | Account status (remaining operations and signatures). | [optional] 



## Enum: CompanyEnum


* `Read` (value: `"Read"`)

* `Write` (value: `"Write"`)





## Enum: SendEnum


* `Read` (value: `"Read"`)

* `Write` (value: `"Write"`)





## Enum: ReceiveEnum


* `Read` (value: `"Read"`)

* `Write` (value: `"Write"`)





## Enum: WebhookEnum


* `Read` (value: `"Read"`)

* `Write` (value: `"Write"`)





## Enum: UpdateEnum


* `Read` (value: `"Read"`)





## Enum: LogEnum


* `Read` (value: `"Read"`)





## Enum: WebhookhistoryEnum


* `Read` (value: `"Read"`)





## Enum: ExportEnum


* `Read` (value: `"Read"`)





## Enum: StatusEnum


* `Read` (value: `"Read"`)




