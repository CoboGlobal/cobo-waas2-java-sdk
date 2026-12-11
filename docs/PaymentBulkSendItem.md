

# PaymentBulkSendItem


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bulkSendItemId** | **String** | The bulk send item ID. |  |
|**tokenId** | **String** | The token ID of the cryptocurrency to be sent to the recipient. |  |
|**receivingAddress** | **String** | The receiving address. |  |
|**amount** | **String** | The amount of the cryptocurrency to be sent to the recipient. |  |
|**description** | **String** | A note or comment about the bulk send item. |  [optional] |
|**txHash** | **String** | The transaction hash of the bulk send item. |  [optional] |
|**status** | **PaymentBulkSendItemStatus** |  |  |
|**validationStatus** | **PaymentBulkSendItemValidationStatus** |  |  |
|**failedReason** | **String** | The reason why the bulk send item failed. |  [optional] |
|**transactions** | [**List&lt;PaymentTransaction&gt;**](PaymentTransaction.md) | An array of transactions associated with this bulk send item. |  [optional] |



