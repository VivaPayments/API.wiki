Gettransactions allows you to obtain:  

* Details for all successful transactions for a given Payment Order.  

* A list of all successful transactions that occurred on a given day.   

## Request Information  
### Parameters  

* **MerchantId** ( _guid_ ): Your unique merchant ID accessible from your profile.  
_Note: For the demo environment, use the MerchantId 0B586B1C-84AE-4259-8C93-DCDCB0266B86_  

* **Password** ( _string_ ): Your transaction password, defined in your profile. This is different from the password you use to access your account from the Hellas Pay website.  
_Note: For the demo environment, use the Password %^&YHNmju_  

* **Date** ( _date_ ): A given day for which all transactions will be returned  

* **OrderCode** ( _long_ ): A valid 12 digit Payment Order code  

### Sample Request
`/api/transactions/?ordercode=175936509216&merchantId=5a0ca17d-5dfa-46ae-ae39-6f8f8cb5eede&password=foo`

## Response Information

* **ErrorCode**: If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText**: If the _ErrorCode_ is not 0, a descriptive error message is returned.  

* **TimeStamp**: The server date and time that the Payment Order creation was completed.  
  

### Sample Response
<pre>{
  "Transactions": [
    {
      "TransactionId": "b1a3067c-321b-4ec6-bc9d-1778aef2a19d",
      "MerchantId": "21192b18-78cc-4643-b8ae-e796318dbb38",
      "StatusId": "F",
      "ParentId": "ce5de8be-bed6-494c-8988-f07841221ba8",
      "Fee": 1.0,
      "Amount": 10.0,
      "Commission": 2.0,
      "MerchantTrns": "Your Ref",
      "CustomerTrns": "Description provided by the customer",
      "CreatedBy": "username",
      "ClearanceDate": "2012-12-24T15:21:44.3243753+02:00",
      "InsDate": "2012-12-24T15:21:44.3243753+02:00",
      "Payment": {
        "ChannelId": "cdbc3eb0-7f51-49dc-b447-a6e38b68a438",
        "RecurringSupport": true,
        "Installments": 4,
        "Email": "customer@domain.com",
        "FullName": "Customer Name",
        "SourceCode": "default",
        "Order": {
          "OrderCode": 175936509216,
          "ChannelId": "93b1a083-2594-4383-a0e2-7d391b746237",
          "SourceCode": "default",
          "RequestLang": "en-US",
          "Tags": [
            "sample string 1",
            "sample string 2",
            "sample string 3"
          ]
        }
      },
      "CreditCard": {
        "CardHolderName": "Cardholder Name",
        "Number": "123456XXXXXX1234",
        "Token": "sample string 3",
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