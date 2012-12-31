This API call allows you to make a new payment by either commiting an already authorized transaction or by making a recurring payment. The latter is only permitted if the following two conditions are met:  

* The cardholder has already been charged succesfully in the past  

* The cardholder has agreed on allowing recurring payments on their card  

## Request Information  
### Parameters  

**SourceCode** -  
**MerchantTrns** -  
**CustomerTrns** -  
**ActionUser** -  


* **MerchantId** ( _guid_ ): Your unique merchant ID accessible from your profile.  
_Note: For the demo environment, use the MerchantId 0B586B1C-84AE-4259-8C93-DCDCB0266B86_  

* **Password** ( _string_ ): Your transaction password, defined in your profile. This is different from the password you use to access your account from the Viva website.  
_Note: For the demo environment, use the Password %^&YHNmju_  

* **Amount** ( _int64_ ): The amount requested in cents (amount in euros x 100). For capturing athorized transactions, it should not exceed the amount entered in the original PreAuth.
_Note: If you want to create a payment for 100,37 €, you need to pass the value 10037_  

* **Installments** ( _int_ ): This Optional parameter defines the number of installmens for the payment.
_Note: Acceptable values `1` to `48`_  

* **TaxCardNumber** ( _string_ ): This Optional parameter is the 10 digit unique Tax Card (Κάρτα Αποδείξεων) number of the cardholder.

### Sample Request
`/api/transactions/252b950e-27f2-4300-ada1-4dedd7c17904`
<pre>{
  "TimeOut": 2,
  "Installments": 5,
  "TaxCardNumber": "sample string 7",
  "ServiceId": 8,
  "Amount": 9,
  "SourceCode": "sample string 10",
  "ResellerSourceCode": "sample string 11",
  "MerchantTrns": "sample string 12",
  "CustomerTrns": "sample string 13",
  "MerchantId": "b1038eee-735d-49c8-b196-8b165afd1c54",
  "ResellerId": "0ba60359-44e7-4f85-9215-1684e635cdee",
  "Password": "sample string 15",
  "ActionUser": "sample string 16"
}</pre>

## Response Information

Method Output: `TransactionResult` object with the following documented attributes:  

* **TimeStamp** ( _datetime_ ): The server date and time that the Payment Order creation was completed.  

* **TransactionId** ( _guid_ ): The unique id for the new transaction.

* **StatusId** ( _string_ ): The current status of the transaction (see the [list of available statuses](https://github.com/Hellas-Pay/API-Examples/wiki/Transaction-object))

* **ErrorCode** ( _int_ ): If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText** ( _string_ ): If the _ErrorCode_ is not 0, a descriptive error message is returned.  

### Sample Response
<pre>{
  "TransactionId": "bd5390a9-5870-4d8d-abea-7f5a94f9cecc",
  "StatusId": "sample string 1",
  "ErrorCode": 3,
  "ErrorText": "sample string 4",
  "TimeStamp": "2012-12-24T15:23:38.5157933+02:00"
}</pre>