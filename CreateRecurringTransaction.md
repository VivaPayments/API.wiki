This API call allows you to make a new payment by either commiting an already authorized transaction or by making a recurring payment. The latter is only permitted if the following two conditions are met:  

* The cardholder has already been charged succesfully in the past  

* The cardholder has agreed on allowing recurring payments on their card  

## Request Information  
### Parameters  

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
  "Installments": 0,
  "TaxCardNumber": "0200555505",
  "Amount": 500,
  "MerchantTrns": "Your Reference",
  "CustomerTrns": "Description for the customer receipt",
  "MerchantId": "b1038eee-735d-49c8-b196-8b165afd1c54",
  "Password": "your password",
  "ActionUser": "user that initiated the call"
}</pre>

## Response Information

Method Output: `TransactionResult` object with the following documented attributes:  

* **TimeStamp** ( _datetime_ ): The server date and time that the Payment Order creation was completed.  

* **TransactionId** ( _guid_ ): The unique id for the new transaction.

* **StatusId** ( _string_ ): The current status of this transaction. It can have one of the following values:  

        E - The transaction was not completed because of an error
        A - The transaction is in progress
        M - The cardholder has disputed the transaction with the issuing Bank
        U - A disputed transaction has been refunded
        X - The transaction was cancelled by the merchant
        R - The transaction has been fully or partially refunded
        F - The transaction has been completed successfully  


* **ErrorCode** ( _int_ ): If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText** ( _string_ ): If the _ErrorCode_ is not 0, a descriptive error message is returned.  

### Sample Response
<pre>{
  "TransactionId": "bd5390a9-5870-4d8d-abea-7f5a94f9cecc",
  "StatusId": "F",
  "ErrorCode": 0,
  "ErrorText": "Error Message",
  "TimeStamp": "2012-12-24T15:23:38.5157933+02:00"
}</pre>