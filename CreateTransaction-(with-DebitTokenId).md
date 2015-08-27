This Api call allows you to charge a client wallet where a DebitToken has already been approved.<br />
Please refer to [Create Debit Token Guide](Create-Debit-Token) for instructions on how to create a Debit Token.

## Request Information  
### Parameters  


* **Amount** ( _int64_ ): The amount requested in cents (amount in euros x 100). For capturing athorized transactions, it should not exceed the amount entered in the original PreAuth.
_Note: If you want to create a payment for 100,37 €, you need to pass the value 10037_  

* **OrderCode** ( _int32_ ): The OrderCode that will be used for this transaction 

* **DebitTokenId** ( _int32_ ): The DebitTokenId that targets the client you want to charge. __Note__ The DebitTokenId needs to already be accepted by the client

* **PaymentMethodId** ( _byte_ ): The desired Payment Method (currently only Wallet Charge is supported, so this property accepts value __8__ only)


### Sample Request
> POST `/api/transactions/`

```json
{
    "OrderCode": 641641072606,
    "Amount": 100,
    "DebitTokenId":417986708766,
    "PaymentMethodId":8
}
```

### Sample Response

```json
{
  "Amount": 1,
  "StatusId": "F",
  "TransactionId": "c4159b6b-1288-4785-a5ad-d8f0b62d5335",
  "RemainingRefunds": null,
  "AuthorizationId": null,
  "ErrorCode": 0,
  "ErrorText": null,
  "TimeStamp": "2015-06-25T17:16:10.4957416+03:00"
}
```