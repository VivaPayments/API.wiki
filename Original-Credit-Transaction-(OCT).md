OCT API call allows you to directly pay an amount to a card. 
It is essentially a typical refund transaction, which allows you, though, to return money to the card, irrespective of the original payment amount.<br />
<br />
__Note:__ You need to specifically be granted access to this API call, so please request permission by mailing support@vivapayments.com

<table>
<tr><td>Function Name</td><td>OCT</td></tr>
<tr><td>Method</td><td>HTTP DELETE</td></tr>
<tr><td>Authentication</td><td>HTTP Authentication<br />(username = MerchantId and password = API key) </td></tr>
<tr><td>URL</td><td>https://www.vivapayments.com/api/transactions/<strong>{TransactionId}</strong>?Amount=<strong>{amount}</strong>&<strong>ServiceId=6<strong></strong></td></tr>
<tr><td>Demo URL</td><td>https://demo.vivapayments.com/api/transactions/<strong>{TransactionId}</strong>?Amount=<strong>{amount}</strong>&<strong>ServiceId=6<strong></td></tr>
</table>

<table>
<tr><th>Parameter</th><th>Description</th><th>Type</th><th>Mandatory</th></tr>
<tr><td>TransactionId</td><td>The TransactionId of the original payment transaction (type 5 or 6)</td><td>Guid</td><td>Yes</td></tr>
<tr><td>Amount</td><td>The amount, in cents, to be returned</td><td>Long</td><td>Yes</td></tr>
<tr><td>ServiceId</td><td>You need to pass the value 6 in order to perform an OCT</td><td>Byte</td><td>Yes</td></tr>
<tr><td>MerchantTrns</td><td>An ID or a short description that helps you uniquely identify the transaction. For example, this can be your customer order reference number</td><td>String</td><td>No</td></tr>
<tr><td>CustomerTrns</td><td>A friendly description that you want to display to the cardholder. This description appears on the receipt the cardholder receives</td><td>String</td><td>No</td></tr>
</table>

Please refer also to [CancelTransaction](/VivaPayments/API/wiki/CancelTransaction) method call of the public Api.


### Sample Request

> DELETE https://demo.vivapayments.com/api/transactions/8b303338-2ab5-4b71-a077-3c0139cd6a8b?amount=150&ServiceId=6

### Sample Response
```json
{
  "Amount": -1.5,
  "StatusId": "F",
  "TransactionId": "45b02deb-dbe6-487d-8882-1da4122ed466",
  "RemainingRefunds": null,
  "AuthorizationId": "612132",
  "ErrorCode": 0,
  "ErrorText": null,
  "TimeStamp": "2015-06-18T12:39:00.1139811+03:00"
}
```

A valid OCT API call will result in http status code 200 along with an object as shown above. All preliminary checks are carried out to ensure the Merchant has the rights and sufficient balance to perform the operation