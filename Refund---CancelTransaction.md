This method allows you to:  

* Cancel a card payment occured within the same business day (till 22:00 GMT+2). 

* Make a partial or full refund of a successful payment that has already been cleared.

* **Make sure that you have enabled "Refunds through API from your Viva Wallet Accounts Settings > API Settings" to avoid getting an error**


## Request Information  
### Parameters  

* **Amount** ( _int64_ ): The amount that will be refunded in cents (amount in euros x 100). It should not exceed the of the original payment.
_Note: If you want to create a payment for 100,37 €, you need to pass the value 10037_  

* **ActionUser** ( _string_ ): The username that initiated this action, used optionally for your own logging purposes. 


### Sample Request
> DELETE `/api/transactions/101f4704-8464-42cc-ba9a-5399d142b9b8?amount=100`

## Response Information

* **TimeStamp** ( _datetime_ ): The server date and time that the Payment Order creation was completed in ISO 8601 format.  

* **TransactionId** ( _uuid_ ): The unique id for the new transaction.

* **StatusId** ( _string_ ): The current status of this transaction. It can have one of the following values:  

        E - The transaction was not completed because of an error
        A - The transaction is in progress
        M - The cardholder has disputed the transaction with the issuing Bank
        U - A disputed transaction has been refunded
        X - The transaction was cancelled by the merchant
        R - The transaction has been fully or partially refunded
        F - The transaction has been completed successfully  

* **ErrorCode** ( _int32_ ): If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText** ( _string_ ): If the _ErrorCode_ is not `0`, a descriptive error message is returned.  


### Sample Response
<pre>{
  "TransactionId": "101f4704-8464-42cc-ba9a-5399d142b9b8",
  "StatusId": "F",
  "ErrorCode": 0,
  "ErrorText": "",
  "TimeStamp": "2012-12-24T16:29:00.2339259+02:00"
}</pre>