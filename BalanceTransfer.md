BalanceTransfer API call enables you to transfer money from any of your wallets to a target wallet (client or Merchant).<br />
<br />
__Note:__ You need to specifically be granted access to this API call, so please request permission by mailing support@vivapayments.com

<table>
<tr><td>Function Name</td><td>BalanceTransfer</td></tr>
<tr><td>Method</td><td>HTTP POST</td></tr>
<tr><td>Authentication</td><td>HTTP Authentication<br />(username = MerchantId and password = API key) </td></tr>
<tr><td>URL</td><td>https://www.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer?TargetPersonId=<strong>{TargetPersonId}</strong> 
or<br />
https://www.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer/<strong>{TargetWalletId}</strong>
</td></tr>
<tr><td>Demo URL</td><td>https://demo.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer?TargetPersonId=<strong>{TargetPersonId}</strong>
or<br />
https://demo.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer/<strong>{TargetWalletId}</strong>
</td></tr>
</table>

| Function Name|BalanceTransfer|
| :------------- |:-------------|
| Method | HTTP POST| 
| Authentication | HTTP Authentication<br />(username = MerchantId and password = API key)|  
| URL| https://www.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer?TargetPersonId=<strong>{TargetPersonId}</strong> 
or<br />
https://www.vivapayments.com/api/wallets/<strong>{WalletId}</strong>/balancetransfer/<strong>{TargetWalletId}</strong>| Programming Experience |
| Payment Notification | Send [payment notifications (email invoices)](https://github.com/VivaPayments/API/wiki#payment-notifications) to request payments |    Web browser |
| Virtual Terminal | Key in payments from your browser with [Virtual Terminal](https://github.com/VivaPayments/API/wiki#virtual-terminal) and get paid fast. |    Web browser |
| Custom Integration | Integrate with our [API](https://github.com/VivaPayments/API/wiki#other-functions-supported-via-the-api) or [Native Checkout](https://github.com/VivaPayments/API/wiki#native-checkout) form | Programming Experience |



<table>
<tr><th>Parameter</th><th>Description</th><th>Type</th><th>Mandatory</th></tr>
<tr><td>WalletId</td><td>The WalletId the money originate from</td><td>Long</td><td>Yes</td></tr>
<tr><td>TargetPersonId</td><td>The PersonId the money are targeted to</td><td>Guid</td><td>Yes</td></tr>
<tr><td>TargetWalletId</td><td>(Optionally instead of TargetPersonId) The WalletId the money are targeted to</td><td>Long</td><td>Yes</td></tr>
<tr><td>Amount</td><td>The amount, in cents, to be transfered</td><td>Long</td><td>Yes</td></tr>
<tr><td>Description</td><td>A string denoting the reason of transfer. Appears on target person's wallet statement</td><td>String</td><td>No</td></tr>
</table>

## Sample Request

> POST https://demo.vivapayments.com/api/wallets/110357172603/balancetransfer?targetPersonId=792C3376-2C29-4FA2-9952-04202C5CE303

```json
{
   "Amount": 1000,
   "Description": "Description text here"
}
```

## Sample Response
```json
{
  "DebitTransactionId": "eee0beff-7cd7-4b10-afae-e423712d52cb",
  "CreditTransactionId": "5f6da41c-5334-462c-877f-96d79a9b8d1e"
}
```

A valid BalanceTransfer API call will result in http status code 200, along two TransactionIds, as shown above. All preliminary checks are carried out to ensure both wallets are valid and active and source wallet has sufficient balance to perform the operation

__Note:__ `DebitTransactionId` is the transaction that unloads your wallet. `CreditTransactionId` is the transaction that loads the target person's wallet.