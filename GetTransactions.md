Gettransactions allows you to obtain:  

* Details for all transactions for a given Payment Order.  

* A list of all transactions that occurred on a given day.

* A list of all transactions for a given Source Code for a specific day.   

## Request Information  
### Action
> GET `/api/transactions/{id}`
 
### Parameters  

* **id** ( _guid_ ): The id of a specific transaction

* **date** ( _date_ ): A given day for which all transactions will be returned  

* **clearancedate** ( _date_ ): If we want to get all transactions that were cleared on a specific date  

* **ordercode** ( _int64_ ): A valid 12/16 digit Payment Order code

* **sourcecode** ( _string_ ): The Source Code for which the transaction has been setup  

_Note 1_: The {id} segment is optional.<br/>
_Note 2_: _SourceCode_ is case-sensitive.<br/>
_Note 3_: _SourceCode_ needs also the _date_ or the _ordercode_ parameter.

### Sample Requests
> GET `/api/transactions/b1a3067c-321b-4ec6-bc9d-1778aef2a19d`<br />
> GET `/api/transactions/?ordercode=175936509216`<br />
> GET `/api/transactions/?date=2018-08-27`<br />
> GET `/api/transactions/?clearancedate=2018-08-27`<br />
> GET `/api/transactions/?sourcecode=Default&date=2018-08-27`<br />

## Response Information

* **ErrorCode**: If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText**: If the _ErrorCode_ is not `0`, a descriptive error message is returned.  

* **TimeStamp**: The server date and time that the response to this method call was created in ISO 8601 format.  
  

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

<a name="statuses"></a>
The result of the transaction is identified by the **StatusId** parameter. It can have one of the following values:  

        E  - The transaction was not completed because of an error
        A  - The transaction is in progress
        M  - The cardholder has disputed the transaction with the issuing Bank
        MA - Dispute Awaiting Response
        MI - Dispute in Progress
        ML - A disputed transaction has been refunded (Dispute Lost)
        MW - Dispute Won
        MS - Suspected Dispute
        X  - The transaction was cancelled by the merchant
        R  - The transaction has been fully or partially refunded
        F  - The transaction has been completed successfully
        
        
 
The transaction type is identified by the **TransactionTypeId** parameter and its corresponding **name** parameter. They can have one of the following value pairs:

        TransactionTypeId	Name			        Description
        0	                CardCapture		        A Capture event of a preAuthorized transaction
        1	                CardPreauth		        Authorization hold
        4	                CardRefund		        Refund transaction
        5	                CardCharge		        Card payment transaction*
        6	                CardChargeInstallments	        A card payment that will be done with installments
        7	                Void			        A payment cancelation
        9	                Wallet Payment		    A Wallet Payment
        11	                Wallet Refund		    A Refund of a Wallet Payment
        13                  Claim Refund            Refund transaction for a claimed transaction
        15	                Dias			        Payment made through the DIAS system
        16                  PaymentFromReseller     Cash Payments, through the Viva Payments Authorised Resellers Network
        18	                RefundInstallments      A Refunded installment


\* Note that a "Payment with Installments", is always shown as a group, comprising of one initial `Type 6` transaction (the initial command) and several `Type 5` transactions (the installments), one for every subsequent month. The initial (`Type 6`) transaction, indicates the total number of monthly installments using the "Installments" parameter. Every installment (`Type 5`), will always have the "ParentId" of the initial (`Type 6`) transaction and the parameters "TotalInstallments" and "CurrentInstallment" set accordingly.

\*\* The transactions that reverse previous payments have always a negative amount. Those transactions are RefundCard (`Type 4`), Void (`Type 7`) and RefundInstallments (`Type 18`).