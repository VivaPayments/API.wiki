Gettransactions allows you to obtain:  

* Details for all successful transactions for a given Payment Order.  

* A list of all successful transactions that occurred on a given day.   

## Request Information  
### Parameters  

* **Date** ( _date_ ): A given day for which all transactions will be returned  

* **OrderCode** ( _int64_ ): A valid 12 digit Payment Order code  

The {id} segment is optional

### Sample Requests
`/api/transactions/b1a3067c-321b-4ec6-bc9d-1778aef2a19d`<br />
`/api/transactions/?ordercode=175936509216`

## Response Information

* **ErrorCode**: If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText**: If the _ErrorCode_ is not `0`, a descriptive error message is returned.  

* **TimeStamp**: The server date and time that the Payment Order creation was completed in ISO 8601 format.  
  

### Sample Response
<pre>{
  "Transactions": [
    {
      "TransactionId": "b1a3067c-321b-4ec6-bc9d-1778aef2a19d",
      "MerchantId": "21192b18-78cc-4643-b8ae-e796318dbb38",
      "ResellerId": null,
      "StatusId": "F",
      "ParentId": "ce5de8be-bed6-494c-8988-f07841221ba8",
      "Fee": 1.0,
      "Amount": 10.0,
      "Commission": 2.0,
      "MerchantTrns": "Your Ref",
      "CustomerTrns": "Description that the customer sees",
      "CreatedBy": "username",
      "SourceCode": "default",
      "ResellerSourceCode": null,
      "ClearanceDate": "2012-12-24T15:21:44.3243753+02:00",
      "InsDate": "2012-12-24T15:21:44.3243753+02:00",
      "Order": {
        "OrderCode": 175936509216,
        "ChannelId": "93b1a083-2594-4383-a0e2-7d391b746237",
        "ResellerId": null,
        "SourceCode": "default",
        "ResellerSourceCode": null,
        "RequestLang": "en-US",
        "Tags": [
          "sample string 1",
          "sample string 2",
          "sample string 3"
        ]
      },
      "Payment": {
        "ChannelId": "cdbc3eb0-7f51-49dc-b447-a6e38b68a438",
        "RecurringSupport": true,
        "Installments": 4,
        "Email": "customer@domain.com",
        "Phone": "2131234567"
        "FullName": "Customer Name",     
      },
      "CreditCard": {
        "CardHolderName": "Cardholder Name",
        "Number": "123456XXXXXX1234",
        "Token": "sample string 3",
        "CountryCode" : "GR",
        "CardIssuingBank" : "EFG EUROBANK",        
        "CardType": {
          "CardTypeId": 1,
          "Name": "VISA"
        }
      },
      "TransactionType": {
        "TransactionTypeId": 1,
        "Name": "Charge"
      }
    }
  ],
  "ErrorCode": 0,
  "ErrorText": "Error",
  "TimeStamp": "2012-12-24T15:21:44.3263755+02:00"
}</pre>


The result of the transaction is identified by the **StatusId** parameter. It can have one of the following values:  

        E - The transaction was not completed because of an error
        A - The transaction is in progress
        M - The cardholder has disputed the transaction with the issuing Bank
        U - A disputed transaction has been refunded
        X - The transaction was cancelled by the merchant
        R - The transaction has been fully or partially refunded
        F - The transaction has been completed successfully  


The transaction type is identified by the **TransactionTypeId** parameter and its corresponding **name** parameter. They can have one of the following value pairs:

        TransactionTypeId	Name			        Description
        0	                Capture			        Completed preAuthorized transaction
        1	                PreAuth			        Authorization hold
        3	                UpdateTaxCard	        Tax Card receipt transaction
        4	                RefundCard		        Refund transaction
        5	                ChargeCard		        Card payment
        6	                Installments	        Installment paid
        7	                Void			        A cancelled transaction
        15	                Dias			        Payment made through the DIAS system
        18	                RefundInstallments      Refunded installment
        19                  Clearance               Clearance of a transactions batch
        22	                ReverseTaxCard	        Refund previous tax card transaction
        24                  BankTranfer             Bank Transfer command 