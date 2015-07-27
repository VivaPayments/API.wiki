DirectDebits is a powerful feature, which allows you to gain access to another merchant's or client's wallet and transfer funds to yours.

__CreateDebitToken__ API Method allows you to generate a token you can then give to a wallet holder, to gain access to his wallet. The target client or merchant, by using the WebSelfCare environment, needs to explicitly allow the access to one of his wallets.<br />
<br />

## Request Information

> POST /api/DebitTokens

<br />
__Parameters__

* **MerchantTrns** ( _string_ ): This can either be an ID or a short description that helps you uniquely identify the request. _Note: The maximum length of this parameter is limited to 50 characters_

Several **[Optional Parameters](Optional-Parameters)** are also supported.  

## Response Information

* **DebitTokenId** ( _int64_ ): The Token you need to give to the merchant whose wallet you want access to. 

* **MerchantTrns** ( _string_ ): The MerchantTrns you passed as input to this API method call

## Sample Request
```json
{
    "MerchantTrns": "1234"
}
```

## Sample Response
```json
{
  "WalletId": null,
  "DebitTokenId": 941254394470,
  "LastUsed": null,
  "MerchantTrns": "1234"
}
```